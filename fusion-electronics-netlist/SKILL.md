---
name: fusion-electronics-netlist
description: Use this when you need an Autodesk Fusion electronics design's netlist with pin names AND physical pad numbers, read through the Fusion MCP inside Fusion on the user's PC; never infer pin roles from ids or from library labels.
metadata:
  version: 1.3.0
---
# Fusion electronics netlist with pin names and pads

The Fusion MCP is Autodesk's built-in closed server inside Fusion at http://localhost:27182/mcp on the user's PC. Run calls in a shell on that machine.

Alternative for small reads: when the `fusion-electronics` server (groundplane-studio/fusion-electronics-mcp) is available, `get_part(ref)` returns each pin with its pad, direction and net, and `get_net(name)` and `list_nets` return nets, from one export of the open design. Use it to cross-check a join or read one part or net without the table dump. It has no full Pin/Contact/Gate/Device/Package/Variant tables, so keep this skill for the full netlist with identity proofs. Rules and tools for that server: fusion-electronics-review. This skill's built-in connector (127.0.0.1:27182) is for reads and 3D only: it has no electronics write tool. Board and schematic edits go through the `fusion-electronics` server, never through this connector.

## Rules
- Never infer pin roles from numeric ids or datasheet order. Read electronics.Pin and join. If the join fails, report the gap.
- A library pin name is a label, not a terminal. The physical truth is the pad: join Pin -> Contact (pad number) -> the manufacturer pinout for the exact part number and package. Where the label and the datasheet function for that pad disagree, the pad wins; report every disagreement as a library defect.
- Mark each pad function READ (text-extracted from the datasheet pin table) or UNVERIFIED (read from a drawing, recalled, or assumed). Downstream verdicts must not rest on UNVERIFIED pad functions.
- Fail the join if any PinRef lacks a Part, Pin, Contact or Net row; print the counts. Never substitute placeholders silently.
- Put the whole job in ONE script file and run it with `powershell -ExecutionPolicy Bypass -File`, for this one script that you just wrote only; never bypass the policy for a downloaded script. Shell state does not persist between calls.
- Every run repeats the handshake: POST initialize (Accept: application/json, text/event-stream), keep the Mcp-Session-Id response header on all later calls, then POST notifications/initialized.
- pagination.limit must be 1000 or less; loop on hasMore and nextOffset.
- Send bodies as UTF-8 bytes; strip SSE `data:` lines from responses.
- If both servers are available, a pad or net that differs between `get_part`/`get_net` and the joined tables is a defect to report, not to resolve silently.

## Steps
1. Tools: `fusion_mcp_electronics_read` (entity_type, object.fields, filters, pagination) and `fusion_mcp_execute` with featureType script and object.script (Python), used to open and activate documents.
2. Find the design: in a script, walk app.documents and each dataFile.parentFolder.dataFiles, printing name, fileExtension (fsch schematic, fbrd board, fprj project) and id. Open a missing one with `app.documents.open(dataFile, True)`. Own hub only.
3. Before each read, close every other electronics document, then open and activate only the target SchematicDocument (objectType ends with SchematicDocument; normalise U+2212 to '-'). electronics_read reads the bound document, and activation alone can leave every table bound to the previously read document.
3a. Identity proof, before using any table: (a) the Part refdes set contains the refdes you expect, including one unique to the target and none unique to a sibling; (b) object ids do not overlap a previous pull of a sibling; (c) every PinRef resolves to a Pin, Part and Net row. Compare dumps with the JSON-RPC id stripped; a hash difference alone proves nothing. Reject the pull on any failure. Never trust an activation log message as proof.
3b. Verify the document read is the built revision: read the matching BoardDocument too (Element, Signal and their pads), report schematic-versus-board net differences, and record the document name, version or save date of what was read. Ask the owner which revision was fabricated; until answered, label the netlist "schematic, revision as read; fabricated revision UNKNOWN".
4. Dump per design: Part, Net, PinRef, Pin, Contact, Instance, Gate, Device, DeviceSet, Symbol, Package, Technology, Attribute, Variant, Library, Sheet. One file per table, then zip.
5. Join: each PinRef has part_object_id, pin_object_id, net_object_id; map to Part (name, value), Pin (name, contact_object_id), Contact (pad name) and Net (name) to get net -> Part.Pin[pad]. Then add the datasheet function per pad (net -> Part.pad = function) as a separate column with its citation.
5a. Function table for hand-off: one row per part pin with part, pin, pad, net, and role columns (signal input, feedback, supply/rail reference, bias, load, sense). One connection can have several roles; each role is its own line. Roles not settled by the datasheet are marked UNVERIFIED, never guessed. For every output net, list all its connections.
6. Sanity checks: Part refdes must match the joined netlist refdes; two different designs must give different dumps after stripping JSON-RPC ids; counts of Part, Net, PinRef and Pin rows are reported. On failure, close all other documents, reopen the target, re-dump, and report what is still inconsistent. (Known quirk: the table tools can keep serving the previously bound document; any table, including PinRef and Pin, may be stale, so close other open documents before reading and check that Part contains the expected refdes. No single table is trustworthy on its own.)
7. Copy the zip to the analysis machine and hand the netlist to the model or analysis step, with a header listing what the dump cannot give: rail polarities and voltages (a negative or floating supply is not signed in the data), fitted/DNI state, the fabricated revision, and any pad function marked UNVERIFIED. State in the header that the downstream analysis must trace every connection of each output net as its own path (including connections that act as a supply rail or reference), and that a blind re-check must build its own function table from the dump.

History: 1.3.0 (2026-12-08): cross-pointer to the fusion-electronics server.

# Bash Cards Raw Execution Engine

## 1. Overview
Bash Cards execute QR-encoded Bash scripts directly through a running shell.
The payload never touches the filesystem and does not require chmod +x.
A scanner acts like a keyboard and types either the script itself or a one-line wrapper that reconstructs and runs a compressed payload.

## 2. Execution Model

### Raw stdin execution
A shell is already running.
The scanner types the payload.
The shell executes it exactly as if a human typed it.

### Difference vs file-based scripts
File scripts: stored on disk, need chmod, executed by path.
Bash Cards: no file, no chmod, decoded directly into bash -c.

## 3. Payload Pipeline

### Step 1 — Write normal Bash script
Write your script normally with:
• Finite menus
• Simple number/q inputs
• No dependency on permanent storage

### Step 2 — Compress + Base64
gzip -c card.sh | base64 -w0

Produces a long safe ASCII payload.

### Step 3 — Wrap for execution
bash -c "$(echo H4sIAAAAAAAA... | base64 -d | gunzip)"

Alternate stream form:
echo H4sIAAAAAAAA... | base64 -d | gunzip | bash

## 4. How the Wrapper Works
1. echo prints the base64 text
2. base64 -d decodes
3. gunzip decompresses
4. The full script becomes the argument to bash -c
5. A clean Bash process executes the script

The script never exists as a file, only in memory and scrollback.

## 5. Why No chmod Is Needed
chmod is only required when executing a file directly.
Bash Cards never create a file.
bash -c runs pure text from memory.

## 6. Script Architecture for Cards
Decoded cards usually:
1. Clear and frame the terminal
2. Check environment tools (gzip, base64)
3. Show a tiny menu (1, 2, q)
4. Wait for scanner input
5. Perform the selected action or instruct user to scan another card

Each physical card becomes a modular step in a larger workflow.

## 7. Security Properties

### Benefits
• No on-disk script content  
• Immutable physical payload  
• Deterministic behavior

### Risks
• Base64 + gzip hides content  
• Full-power script execution  
• Scanner trust required

### Mitigations
echo payload | base64 -d | gunzip > inspect.sh  
Review inspect.sh before adding to a deck.  
Avoid destructive primitives.

## 8. Operational Environments
Ideal for:
• Space operations  
• Industrial kiosks  
• Training labs  
• Security research

Hands-free, file-free, deterministic execution.

## 9. Summary
The Bash Cards engine uses:
1. gzip compression  
2. base64 encoding  
3. a one-line bash wrapper  

This produces QR cards that run complex Bash logic entirely in memory, without files, and without chmod.
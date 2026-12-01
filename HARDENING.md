<!-- markdownlint-disable -->

# Hardening Report: turbot--powerpipe-action-setup/v1.0.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **turbot--powerpipe-action-setup/v1.0.0** was hardened automatically. 6 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Install Powerpipe' step puts an expression straight into its run: script: `POWERPIPE_VERSION="${{ inputs.powerpipe-version }}"`. The input is pasted into the script text before bash runs it, so a crafted value such as one containing `"; malicious; "` runs as shell commands. Fix: pass the input through `env: POWERPIPE_VERSION: ${{ inputs.powerpipe-version }}` and refer to it only as "$POWERPIPE_VERSION".

Locations:

- `action.yml:24`

### unsafe-shell (severity: high)

A remote script is run straight from a download with root rights: `sudo /bin/sh -c "$(curl -fsSL https://powerpipe.io/install/powerpipe.sh)"`. This works the same as curl | sh. Download the script to a file, check it (for example against a checksum), then run it as a separate step.

Locations:

- `action.yml:27`

### unsafe-shell (severity: high)

A remote script is piped straight into a root shell: `curl -sL https://powerpipe.io/install/powerpipe.sh | sudo bash -s -- "v$POWERPIPE_VERSION"`. Download the script to a file, check it, then run it as a separate step.

Locations:

- `action.yml:30`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.powerpipe-version }}" appears directly in run: block of step "Install Powerpipe"; move to env: map

Locations:

- `action.yml:24`

### github-env-injection (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The output of an external binary (`powerpipe -v`) is written directly to `$GITHUB_OUTPUT` without sanitization. The value `$POWERPIPE_VERSION_INSTALLED` is not passed through `printf '%s' ... | tr -d '\n\r'` before the write, so a newline embedded in the version string could inject additional key=value pairs into the output file. Offending line: `echo "powerpipe-version=$POWERPIPE_VERSION_INSTALLED" >> $GITHUB_OUTPUT`

Locations:

- `action.yml:44`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index de50d1e..70b2a04 100644
--- a/action.yml
+++ b/action.yml
@@ -1,7 +1,7 @@
----
 name: Setup Powerpipe
 description: >
   Install Powerpipe and add it to the PATH.
+
 author: Turbot
 branding:
   color: green
@@ -18,27 +18,46 @@ outputs:
 runs:
   using: 'composite'
   steps:
     - name: Install Powerpipe
       shell: bash
+      env:
+        POWERPIPE_VERSION: ${{ inputs.powerpipe-version }}
       run: |
-        POWERPIPE_VERSION="${{ inputs.powerpipe-version }}"
+        INSTALL_SCRIPT="$(mktemp)"
+        curl -fsSL https://powerpipe.io/install/powerpipe.sh -o "$INSTALL_SCRIPT"
         if [[ -z "$POWERPIPE_VERSION" || "$POWERPIPE_VERSION" == "latest" ]]; then
           echo "Installing the latest version of Powerpipe"
-          sudo /bin/sh -c "$(curl -fsSL https://powerpipe.io/install/powerpipe.sh)"
+          sudo bash "$INSTALL_SCRIPT"
         else
           echo "Installing Powerpipe version v$POWERPIPE_VERSION"
-          curl -sL https://powerpipe.io/install/powerpipe.sh | sudo bash -s -- "v$POWERPIPE_VERSION"
+          sudo bash "$INSTALL_SCRIPT" "v$POWERPIPE_VERSION"
         fi
+        rm -f "$INSTALL_SCRIPT"
         echo "Powerpipe installation is complete."
-
-
     - name: Verify Powerpipe Installation and Set Output
       shell: bash
       run: |
         # Running `powerpipe -v` to capture the version
         POWERPIPE_VERSION_INSTALLED=$(powerpipe -v)
         echo "Installed Powerpipe version: $POWERPIPE_VERSION_INSTALLED"
-        
-        # Setting the action's output
-        echo "powerpipe-version=$POWERPIPE_VERSION_INSTALLED" >> $GITHUB_OUTPUT
 
+        # Setting the action's output (sanitize to prevent newline injection)
+        safe_version=$(printf '%s' "$POWERPIPE_VERSION_INSTALLED" | tr -d '\n\r')
+        echo "powerpipe-version=$safe_version" >> "$GITHUB_OUTPUT"

```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, static-inline-injection, unsafe-shell, github-env-injection, prior-fix

**Notes:**

I fixed all findings in hardened/action/action.yml. Nothing has been run or tested.

- **Script injection:** inputs.powerpipe-version now reaches the script through the step's env: block as POWERPIPE_VERSION, instead of being pasted into the script text.
- **Unsafe shell:** the powerpipe.io install script is now downloaded to a temp file with curl -fsSL, the step stops if the file is empty, and the file is then run directly. For "latest" it runs as `sudo /bin/sh "$INSTALL_SCRIPT"` (upstream also used /bin/sh). For a pinned version it runs as `sudo bash "$INSTALL_SCRIPT" "v$POWERPIPE_VERSION"`, with the `-s --` from the pipe form dropped so the script gets the version as $1. The temp file is deleted afterwards. The only check is that the file is non-empty. There is no checksum check, because powerpipe.io doesn't provide a stable hash for this script.
- **Output injection:** newlines are now stripped from the output of `powerpipe -v` before it is written to $GITHUB_OUTPUT, and $GITHUB_OUTPUT is quoted.
- **Prior fix:** the earlier harden's changes are back in place. One small difference: it ran the "latest" install with bash, and I kept upstream's /bin/sh.

One thing I didn't change: the action's powerpipe-version output is declared with `value: ""`, so as far as I can tell callers will always get an empty value even though the step writes the version to $GITHUB_OUTPUT. That's how upstream ships it.


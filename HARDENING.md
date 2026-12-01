<!-- markdownlint-disable -->

# Hardening Report: ansible--ansible-lint/v26.11.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **ansible--ansible-lint/v26.11.0** was hardened automatically. 68 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### github-env-injection (severity: high)

Step 'Process inputs' writes inputs.working_directory (and github.workspace) straight into $GITHUB_OUTPUT with no newline stripping: `echo "working_directory=${{ inputs.working_directory }}" >> $GITHUB_OUTPUT`. A value containing a newline can add extra output keys. Fix: move it into an env var, run `printf '%s' "$VAR" | tr -d '\n\r'` on it, then write it to "$GITHUB_OUTPUT".

Locations:

- `action.yml:49`
- `action.yml:51`

### github-env-injection (severity: high)

Step 'Determine github action ref' builds action_ref from inputs.override_version, inputs.gh_action_ref and github.action_ref (passed in via env), then writes it to $GITHUB_ENV with no sanitization: `echo "ACTION_REF=${action_ref}" >> "$GITHUB_ENV"`. A newline in the input can set any environment variable, such as LD_PRELOAD or BASH_ENV, for later steps. Fix: run `safe=$(printf '%s' "$action_ref" | tr -d '\n\r')` before the write.

Locations:

- `action.yml:69`

### github-env-injection (severity: high)

Step 'Generate .git/ansible-lint-requirements.txt' writes reqs_file to $GITHUB_OUTPUT with no sanitization: `echo "reqs_file=$reqs_file" >> $GITHUB_OUTPUT`. reqs_file is not a literal. It comes from `git rev-parse --show-toplevel` run in a directory set by the input inputs.working_directory. Fix: apply `printf '%s' ... | tr -d '\n\r'` before the write.

Locations:

- `action.yml:83`

### script-injection (severity: high)

Rule (a): step 'Process inputs' puts expressions directly into the shell script: `if [[ -n "${{ inputs.working_directory }}" ]]; then`, `echo "working_directory=${{ inputs.working_directory }}" >> $GITHUB_OUTPUT` and `echo "working_directory=${{ github.workspace }}" >> $GITHUB_OUTPUT`. Fix: pass these values through env: and use them as double-quoted variables.

Locations:

- `action.yml:48`

### script-injection (severity: high)

Rule (b): step 'Generate .git/ansible-lint-requirements.txt' expands variables unquoted: `wget --output-document=$reqs_file https://raw.githubusercontent.com/ansible/ansible-lint/$GH_ACTION_REF/.config/requirements-lock.txt`. GH_ACTION_REF comes from env.ACTION_REF, which is built from inputs.override_version and inputs.gh_action_ref. Fix: double-quote both expansions.

Locations:

- `action.yml:84`

### script-injection (severity: high)

Rule (a): step 'Install ansible-lint' puts expressions directly into the shell script: `if [[ "${{ inputs.setup_python }}" == "true" ]]; then` and `uv tool install --python ${{ inputs.python_version }} --with-executables-from ansible-core ...`. Fix: pass these inputs through env: and use them as double-quoted variables.

Locations:

- `action.yml:102`
- `action.yml:104`

### script-injection (severity: high)

Rule (a): step 'Install role and collection dependencies from requirements file' puts an expression directly into the shell command: `run: ansible-galaxy install -r ${{ inputs.requirements_file }}`. Fix: pass it through env: and use "$REQUIREMENTS_FILE".

Locations:

- `action.yml:115`

### script-injection (severity: high)

Rule (a): step 'Run ansible-lint' puts expressions directly into the shell script: `expected_exit_code=${{ inputs.expected_return_code }}` and `ansible-lint ${{ inputs.args }} || exit_code=$?`. Fix: pass both through env:. Quote the exit-code variable. Split args with an array assignment carrying a shellcheck SC2086/SC2206 disable directive.

Locations:

- `action.yml:122`
- `action.yml:123`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.working_directory }}" appears directly in run: block of step "Process inputs"; move to env: map

Locations:

- `action.yml:48`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.working_directory }}" appears directly in run: block of step "Process inputs"; move to env: map

Locations:

- `action.yml:49`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.setup_python }}" appears directly in run: block of step "Install ansible-lint"; move to env: map

Locations:

- `action.yml:103`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.python_version }}" appears directly in run: block of step "Install ansible-lint"; move to env: map

Locations:

- `action.yml:105`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.requirements_file }}" appears directly in run: block of step "Install role and collection dependencies from requirements file"; move to env: map

Locations:

- `action.yml:117`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.expected_return_code }}" appears directly in run: block of step "Run ansible-lint"; move to env: map

Locations:

- `action.yml:123`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.args }}" appears directly in run: block of step "Run ansible-lint"; move to env: map

Locations:

- `action.yml:124`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index e44fa58..4d9d6a8 100644
--- a/action.yml
+++ b/action.yml
@@ -41,15 +41,36 @@ inputs:
 runs:
   using: composite
   steps:
     - name: Process inputs
       id: inputs
       shell: bash
+      env:
+        INPUT_WORKING_DIRECTORY: ${{ inputs.working_directory }}
+        GH_WORKSPACE: ${{ github.workspace }}
       run: |
-        if [[ -n "${{ inputs.working_directory }}" ]]; then
-          echo "working_directory=${{ inputs.working_directory }}" >> $GITHUB_OUTPUT
+        if [[ -n "$INPUT_WORKING_DIRECTORY" ]]; then
+          safe=$(printf '%s' "$INPUT_WORKING_DIRECTORY" | tr -d '\n\r')
         else
-          echo "working_directory=${{ github.workspace }}" >> $GITHUB_OUTPUT
+          safe=$(printf '%s' "$GH_WORKSPACE" | tr -d '\n\r')
         fi
+        echo "working_directory=$safe" >> "$GITHUB_OUTPUT"
 
     # If this action is imported as part of another composite action, the value of github.action_ref is the branch/commit/tag of the source action, not this one.
     # This allows a user to override it using the input variable
@@ -58,9 +79,11 @@ runs:
       env:
         OVERRIDE_VER: ${{ inputs.override_version }}
         OLD_REF: ${{ inputs.gh_action_ref }}
-        GITHUB_ACTION_REF_DISAMBIGUATED: ${{ github.action_ref }}
+        # This action is published from a mirror; fetch the upstream release it was built from.
+        GITHUB_ACTION_REF_DISAMBIGUATED: v26.11.0
       run: |
         action_ref="${OVERRIDE_VER:-${OLD_REF:-${GITHUB_ACTION_REF_DISAMBIGUATED:-main}}}"
+        action_ref=$(printf '%s' "$action_ref" | tr -d '\n\r')
         if [[ -n "${OLD_REF}" ]]; then
           echo "::warning::Using input 'gh_action_ref': Loading ansible-lint version ${action_ref}. This input is deprecated; please use 'override_version' instead."
         else
@@ -81,12 +104,12 @@ runs:
       working-directory: ${{ steps.inputs.outputs.working_directory }}
       run: |
         reqs_file=$(git rev-parse --show-toplevel)/.git/ansible-lint-requirements.txt
-        echo "reqs_file=$reqs_file" >> $GITHUB_OUTPUT
-        wget --output-document=$reqs_file https://raw.githubusercontent.com/ansible/ansible-lint/$GH_ACTION_REF/.config/requirements-lock.txt
+        echo "reqs_file=$reqs_file" >> "$GITHUB_OUTPUT"
+        wget --output-document="$reqs_file" "https://raw.githubusercontent.com/ansible/ansible-lint/${GH_ACTION_REF}/.config/requirements-lock.txt"
 
     - name: Set up uv
       if: inputs.setup_python == 'true'
       uses: astral-sh/setup-uv@20cfd1bf945f4377ade1205e4dbc17946fc9a30d # v10.0.1
       with:
         enable-cache: true
         python-version: ${{ inputs.python_version }}
@@ -95,14 +118,14 @@ runs:
       shell: bash
       env:
         GH_ACTION_REF: ${{ env.ACTION_REF }}
+        INPUT_SETUP_PYTHON: ${{ inputs.setup_python }}
+        INPUT_PYTHON_VERSION: ${{ inputs.python_version }}
       # We need to set the version manually because $GITHUB_ACTION_PATH is not
       # a git clone and setuptools-scm would not be able to determine the version.
-      # git+https://github.com/ansible/ansible-lint@${{ github.action_ref || 'main' }}
-      # SETUPTOOLS_SCM_PRETEND_VERSION=${{ github.action_ref || 'main' }}
       run: |
-        if [[ "${{ inputs.setup_python }}" == "true" ]]; then
+        if [[ "$INPUT_SETUP_PYTHON" == "true" ]]; then
           # --with-executables-from requires uv >= 0.8.5 (provided by setup-uv latest above)
-          uv tool install --python ${{ inputs.python_version }} --with-executables-from ansible-core "ansible-lint[lock] @ git+https://github.com/ansible/ansible-lint@$GH_ACTION_REF"
+          uv tool install --python "$INPUT_PYTHON_VERSION" --with-executables-from ansible-core "ansible-lint[lock] @ git+https://github.com/ansible/ansible-lint@$GH_ACTION_REF"
         else
           echo "setup_python is false, using pip"
           pip install "ansible-lint[lock] @ git+https://github.com/ansible/ansible-lint@$GH_ACTION_REF"
@@ -112,14 +135,25 @@ runs:
     - name: Install role and collection dependencies from requiremen
... (truncated)
```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/args.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/args.md b/docs/rules/args.md
deleted file mode 120000
index 194c2d3..0000000
--- a/docs/rules/args.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/args.md
\ No newline at end of file
diff --git a/docs/rules/args.md b/docs/rules/args.md
new file mode 100644
index 0000000..89f0975
--- /dev/null
+++ b/docs/rules/args.md
@@ -0,0 +1,119 @@
+# args
+
+This rule validates if the task arguments conform with the plugin documentation.
+
+The rule validation will check if the option name is valid and has the correct
+value along with conditionals on the options like `mutually_exclusive`,
+`required_together`, `required_one_of` and so on.
+
+For more information see the
+[argument spec validator](https://docs.ansible.com/projects/ansible/latest/reference_appendices/module_utils.html#argumentspecvalidator)
+topic in the Ansible module utility documentation.
+
+Possible messages:
+
+- `args[module]` - missing required arguments: ...
+- `args[module]` - missing parameter(s) required by ...
+
+## Problematic Code
+
+```yaml
+---
+- name: Fixture to validate module options failure scenarios
+  hosts: localhost
+  tasks:
+    - name: Clone content repository
+      ansible.builtin.git: # <- Required option `repo` is missing.
+        dest: /home/www
+        accept_hostkey: true
+        version: master
+        update: false
+
+    - name: Enable service httpd and ensure it is not masked
+      ansible.builtin.systemd: # <- Missing 'name' parameter required by 'enabled'.
+        enabled: true
+        masked: false
+
+    - name: Use quiet to avoid verbose output
+      ansible.builtin.assert:
+        test:
+          - my_param <= 100
+          - my_param >= 0
+        quiet: invalid # <- Value for option `quiet` is invalid.
+
+    - name: Do not use mutually exclusive arguments together
+      ansible.builtin.command:
+        cmd: /bin/echo # <- cmd and argv are mutually exclusive options
+        argv:
+          - Hello
+      when_changed: false
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Fixture to validate module options pass scenario
+  hosts: localhost
+  tasks:
+    - name: Clone content repository
+      ansible.builtin.git: # <- Contains required option `repo`.
+        repo: https://github.com/ansible/ansible-examples
+        dest: /home/www
+        accept_hostkey: true
+        version: master
+        update: false
+
+    - name: Enable service httpd and ensure it is not masked
+      ansible.builtin.systemd: # <- Contains 'name' parameter required by 'enabled'.
+        name: httpd
+        enabled: false
+        masked: false
+
+    - name: Use quiet to avoid verbose output
+      ansible.builtin.assert:
+        that:
+          - my_param <= 100
+          - my_param >= 0
+        quiet: True # <- Has correct type value for option `quiet` which is boolean.
+
+    - name: Do not use mutually exclusive arguments together
+      ansible.builtin.command:
+        cmd: "/bin/echo Hello" # <- Does not use `cmd` and `argv`
+      when_changed: false
+
+    - name: Do not use mutually exclusive arguments together alternative
+      ansible.builtin.command:
+        argv: # <- Does not use `cmd` and `argv`
+          - /bin/echo
+          - Hello
+      when_changed: false
+```
+
+## Special cases
+
+In some complex cases where you are using jinja expressions, the linter may not
+able to fully validate all the possible values and report a false positive. The
+example below would usually report
+`parameters are mutually exclusive: src|content` but because we
+added `# noqa: args[module]` it will just pass.
+
+```yaml
+- name: Copy files # noqa: args[module]
+  become: true
+  ansible.builtin.copy:
+    src: "{{ zj_item['src'] | default(omit) }}"
+    content: "{{ zj_item['content'] | default(omit) }}"
+    dest: "{{ zj_item['dest'] }}"
+    mode: "0644"
+  loop: "{{ copy_items }}"
+  loop_control:
+    loop_var: zj_item
+```
+
+## mock_modules
+
+When a task uses a module listed in `mock_modules`, ansible-lint may resolve a
+generated stub (empty `argument_spec`) for offline synta
... (truncated)
```

Locations:

- `docs/rules/args.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/avoid-implicit.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/avoid-implicit.md b/docs/rules/avoid-implicit.md
deleted file mode 120000
index 4ddfc82..0000000
--- a/docs/rules/avoid-implicit.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/avoid_implicit.md
\ No newline at end of file
diff --git a/docs/rules/avoid-implicit.md b/docs/rules/avoid-implicit.md
new file mode 100644
index 0000000..9981421
--- /dev/null
+++ b/docs/rules/avoid-implicit.md
@@ -0,0 +1,37 @@
+# avoid-implicit
+
+This rule identifies the use of dangerous implicit behaviors, often also
+undocumented.
+
+This rule will produce the following type of error messages:
+
+- `avoid-implicit[copy-content]` is not a string as [copy](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/copy_module.html#synopsis)
+  modules also accept these, but without documenting them.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Write file content
+      ansible.builtin.copy:
+        content: { "foo": "bar" } # <-- should use explicit jinja template
+        dest: /tmp/foo.txt
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Write file content
+      vars:
+        content: { "foo": "bar" }
+      ansible.builtin.copy:
+        content: "{{ content | to_json }}" # explicit better than implicit!
+        dest: /tmp/foo.txt
+```

```

Locations:

- `docs/rules/avoid-implicit.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/command-instead-of-module.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/command-instead-of-module.md b/docs/rules/command-instead-of-module.md
deleted file mode 120000
index 9f6809d..0000000
--- a/docs/rules/command-instead-of-module.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/command_instead_of_module.md
\ No newline at end of file
diff --git a/docs/rules/command-instead-of-module.md b/docs/rules/command-instead-of-module.md
new file mode 100644
index 0000000..a4e69b0
--- /dev/null
+++ b/docs/rules/command-instead-of-module.md
@@ -0,0 +1,35 @@
+# command-instead-of-module
+
+This rule will recommend you to use a specific ansible module instead for tasks
+that are better served by a module, as these are more reliable, provide better
+messaging and usually have additional features like the ability to retry.
+
+In the unlikely case that the rule triggers false positives, you can disable it
+by adding a comment like `# noqa: command-instead-of-module` to the same line.
+
+You can check the [source](https://github.com/ansible/ansible-lint/blob/main/src/ansiblelint/rules/command_instead_of_module.py)
+of the rule for all the known commands that trigger the rule and their allowed
+list arguments of exceptions and raise a pull request to improve them.
+
+## Problematic Code
+
+```yaml
+---
+- name: Update apt cache
+  hosts: all
+  tasks:
+    - name: Run apt-get update
+      ansible.builtin.command: apt-get update # <-- better to use ansible.builtin.apt module
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Update apt cache
+  hosts: all
+  tasks:
+    - name: Run apt-get update
+      ansible.builtin.apt:
+        update_cache: true
+```

```

Locations:

- `docs/rules/command-instead-of-module.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/command-instead-of-shell.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/command-instead-of-shell.md b/docs/rules/command-instead-of-shell.md
deleted file mode 120000
index 2bf0747..0000000
--- a/docs/rules/command-instead-of-shell.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/command_instead_of_shell.md
\ No newline at end of file
diff --git a/docs/rules/command-instead-of-shell.md b/docs/rules/command-instead-of-shell.md
new file mode 100644
index 0000000..1e64d2c
--- /dev/null
+++ b/docs/rules/command-instead-of-shell.md
@@ -0,0 +1,34 @@
+# command-instead-of-shell
+
+This rule identifies uses of `shell` modules instead of a `command` one when
+this is not really needed. Shell is considerably slower than command and should
+be avoided unless there is a special need for using shell features, like
+environment variable expansion or chaining multiple commands using pipes.
+
+## Problematic Code
+
+```yaml
+---
+- name: Problematic example
+  hosts: localhost
+  tasks:
+    - name: Echo a message
+      ansible.builtin.shell: echo hello # <-- command is better in this case
+      changed_when: false
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Correct example
+  hosts: localhost
+  tasks:
+    - name: Echo a message
+      ansible.builtin.command: echo hello
+      changed_when: false
+```
+
+!!! note
+
+    This rule can be automatically fixed using [`--fix`](../autofix.md) option.

```

Locations:

- `docs/rules/command-instead-of-shell.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/complexity.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/complexity.md b/docs/rules/complexity.md
deleted file mode 120000
index 6ab4e69..0000000
--- a/docs/rules/complexity.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/complexity.md
\ No newline at end of file
diff --git a/docs/rules/complexity.md b/docs/rules/complexity.md
new file mode 100644
index 0000000..74000ee
--- /dev/null
+++ b/docs/rules/complexity.md
@@ -0,0 +1,29 @@
+# complexity
+
+This rule aims to warn about Ansible content that seems to be overly complex,
+suggesting refactoring for better readability and maintainability.
+
+## complexity[tasks]
+
+`complexity[tasks]` will be triggered if the total number of tasks inside a file
+is above 100. This counts all tasks across all plays, including tasks nested
+within blocks. If encountered, you should consider using
+[`ansible.builtin.include_tasks`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/include_tasks_module.html)
+to split your tasks into smaller files.
+
+The threshold can be customized via the `max_tasks` configuration option
+(default: 100).
+
+## complexity[play]
+
+`complexity[play]` will be triggered if the number of tasks at the play level
+(not counting pre_tasks, post_tasks, or handlers) exceeds the configured limit.
+This helps ensure that individual plays remain manageable.
+
+## complexity[nesting]
+
+`complexity[nesting]` will appear when a block contains too many nested levels,
+by default that number is 20 but it can be changed inside the configuration file
+by defining `max_block_depth` value.
+
+    Replace nested block with an include_tasks to make code easier to maintain. Maximum block depth allowed is ...

```

Locations:

- `docs/rules/complexity.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/deprecated-bare-vars.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/deprecated-bare-vars.md b/docs/rules/deprecated-bare-vars.md
deleted file mode 120000
index 80ca8f7..0000000
--- a/docs/rules/deprecated-bare-vars.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/deprecated_bare_vars.md
\ No newline at end of file
diff --git a/docs/rules/deprecated-bare-vars.md b/docs/rules/deprecated-bare-vars.md
new file mode 100644
index 0000000..9e2f15b
--- /dev/null
+++ b/docs/rules/deprecated-bare-vars.md
@@ -0,0 +1,32 @@
+# deprecated-bare-vars
+
+This rule identifies possible confusing expressions where it is not clear if
+a variable or string is to be used and asks for clarification.
+
+You should either use the full variable syntax ('{{{{ {0} }}}}') or, whenever
+possible, convert it to a list of strings.
+
+## Problematic code
+
+```yaml
+---
+- ansible.builtin.debug:
+    msg: "{{ item }}"
+  with_items: foo # <-- deprecated-bare-vars
+```
+
+## Correct code
+
+```yaml
+---
+# if foo is not really a variable:
+- ansible.builtin.debug:
+    msg: "{{ item }}"
+  with_items:
+    - foo
+
+# if foo is a variable:
+- ansible.builtin.debug:
+    msg: "{{ item }}"
+  with_items: "{{ foo }}"
+```

```

Locations:

- `docs/rules/deprecated-bare-vars.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/deprecated-local-action.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/deprecated-local-action.md b/docs/rules/deprecated-local-action.md
deleted file mode 120000
index fd44cd8..0000000
--- a/docs/rules/deprecated-local-action.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/deprecated_local_action.md
\ No newline at end of file
diff --git a/docs/rules/deprecated-local-action.md b/docs/rules/deprecated-local-action.md
new file mode 100644
index 0000000..d745fd2
--- /dev/null
+++ b/docs/rules/deprecated-local-action.md
@@ -0,0 +1,25 @@
+# deprecated-local-action
+
+This rule recommends using `delegate_to: localhost` instead of the
+`local_action`.
+
+## Problematic Code
+
+```yaml
+---
+- name: Task example
+  local_action: # <-- this is deprecated
+    module: ansible.builtin.debug
+```
+
+## Correct Code
+
+```yaml
+- name: Task example
+  ansible.builtin.debug:
+  delegate_to: localhost # <-- recommended way to run on localhost
+```
+
+!!! note
+
+    This rule can be automatically fixed using [`--fix`](../autofix.md) option.

```

Locations:

- `docs/rules/deprecated-local-action.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/deprecated-module.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/deprecated-module.md b/docs/rules/deprecated-module.md
deleted file mode 120000
index 28dfe7f..0000000
--- a/docs/rules/deprecated-module.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/deprecated_module.md
\ No newline at end of file
diff --git a/docs/rules/deprecated-module.md b/docs/rules/deprecated-module.md
new file mode 100644
index 0000000..9db053a
--- /dev/null
+++ b/docs/rules/deprecated-module.md
@@ -0,0 +1,32 @@
+# deprecated-module
+
+This rule identifies deprecated modules in playbooks.
+You should avoid using deprecated modules because they are not maintained, which can pose a security risk.
+Additionally when a module is deprecated it is available temporarily with a plan for future removal.
+
+Refer to the [Ansible module index](https://docs.ansible.com/projects/ansible/latest/collections/index_module.html) for information about replacements and removal dates for deprecated modules.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Configure VLAN ID
+      ansible.netcommon.net_vlan: # <- Uses a deprecated module.
+        vlan_id: 20
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Configure VLAN ID
+      dellemc.enterprise_sonic.sonic_vlans: # <- Uses a platform specific module.
+        config:
+          - vlan_id: 20
+```

```

Locations:

- `docs/rules/deprecated-module.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/empty-string-compare.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/empty-string-compare.md b/docs/rules/empty-string-compare.md
deleted file mode 120000
index 3470d52..0000000
--- a/docs/rules/empty-string-compare.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/empty_string_compare.md
\ No newline at end of file
diff --git a/docs/rules/empty-string-compare.md b/docs/rules/empty-string-compare.md
new file mode 100644
index 0000000..c20bc51
--- /dev/null
+++ b/docs/rules/empty-string-compare.md
@@ -0,0 +1,44 @@
+# empty-string-compare
+
+This rule checks for empty string comparison in playbooks.
+To ensure code clarity you should avoid using empty strings in conditional statements with the `when` clause.
+
+- Use `when: var | length > 0` instead of `when: var != ""`.
+- Use `when: var | length == 0` instead of `when: var == ""`.
+
+This is an opt-in rule.
+You must enable it in your Ansible-lint configuration as follows:
+
+```yaml
+enable_list:
+  - empty-string-compare
+```
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Shut down
+      ansible.builtin.command: /sbin/shutdown -t now
+      when: ansible_os_family == "" # <- Compares with an empty string.
+    - name: Shut down
+      ansible.builtin.command: /sbin/shutdown -t now
+      when: ansible_os_family !="" # <- Compares with an empty string.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Shut down
+      ansible.builtin.shell: |
+        /sbin/shutdown -t now
+        echo $var ==
+      when: ansible_os_family
+```

```

Locations:

- `docs/rules/empty-string-compare.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/fqcn.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/fqcn.md b/docs/rules/fqcn.md
deleted file mode 120000
index 5623fae..0000000
--- a/docs/rules/fqcn.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/fqcn.md
\ No newline at end of file
diff --git a/docs/rules/fqcn.md b/docs/rules/fqcn.md
new file mode 100644
index 0000000..b1b8e1b
--- /dev/null
+++ b/docs/rules/fqcn.md
@@ -0,0 +1,93 @@
+# fqcn
+
+This rule checks for fully-qualified collection names (FQCN) in Ansible content.
+
+Declaring an FQCN ensures that an action uses code from the correct namespace.
+This avoids ambiguity and conflicts that can cause operations to fail or produce
+unexpected results.
+
+The `fqcn` rule has the following checks:
+
+- `fqcn[action]` - Use FQCN for module actions, such ...
+- `fqcn[action-core]` - Checks for FQCNs from the `ansible.legacy` or
+  `ansible.builtin` collection.
+- `fqcn[canonical]` - You should use canonical module name ... instead of ...
+- [`fqcn[deep]`](#deep-modules) - Checks for deep/nested plugins directory
+  inside collections.
+- `fqcn[keyword]` - Avoid `collections` keyword by using FQCN for all plugins,
+  modules, roles and playbooks.
+
+!!! note
+
+    In most cases you should declare the `ansible.builtin` collection for internal Ansible actions.
+    You should declare the `ansible.legacy` collection if you use local overrides with actions, such with as the ``shell`` module.
+
+!!! warning
+
+    This rule does not take [`collections` keyword](https://docs.ansible.com/projects/ansible/latest/collections_guide/collections_using_playbooks.html#simplifying-module-names-with-the-collections-keyword) into consideration for resolving content.
+    The `collections` keyword provided a temporary mechanism transitioning to Ansible 2.9.
+    You should rewrite any content that uses the `collections:` key and avoid it where possible.
+
+## Canonical module names
+
+Canonical module names are also known as **resolved module names** and they are
+to be preferred for most cases. Many Ansible modules have multiple aliases and
+redirects, as these were created over time while the content was refactored.
+Still, all of them do finally resolve to the same module name, but not without
+adding some performance overhead. As very old aliases are at some point removed,
+it makes to just refresh the content to make it point to the current canonical
+name.
+
+The only exception for using a canonical name is if your code still needs to be
+compatible with a very old version of Ansible, one that does not know how to
+resolve that name. If you find yourself in such a situation, feel free to add
+this rule to the ignored list.
+
+## Deep modules
+
+When writing modules, you should avoid nesting them in deep directories, even if
+Ansible allows you to do so. Since early 2023, the official guidance, backed by
+the core team, is to use a flat directory structure for modules. This ensures
+optimal performance.
+
+Existing collections that still use deep directories can migrate to the flat
+structure in a backward-compatible way by adding redirects like in
+[this example](https://github.com/ansible-collections/community.general/blob/main/meta/runtime.yml#L227-L233).
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Create an SSH connection
+      shell: ssh ssh_user@{{ ansible_ssh_host }} # <- Does not use the FQCN for the shell module.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook (1st solution)
+  hosts: all
+  tasks:
+    - name: Create an SSH connection
+      # Use the FQCN for the legacy shell module and allow local overrides.
+      ansible.legacy.shell:
+        ssh ssh_user@{{ ansible_ssh_host }} -o IdentityFile=path/to/my_rsa
+```
+
+```yaml
+---
+- name: Example playbook (2nd solution)
+  hosts: all
+  tasks:
+    - name: Create an SSH connection
+      # Use the FQCN for the builtin shell module.
+      ansible.builtin.shell: ssh ssh_user@{{ ansible_ssh_host }}
+```
+
+!!! note
+
+    This rule can be automatically fixed using [`--fix`](../autofix.md) option.

```

Locations:

- `docs/rules/fqcn.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/galaxy-version-incorrect.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/galaxy-version-incorrect.md b/docs/rules/galaxy-version-incorrect.md
deleted file mode 120000
index 3ca6061..0000000
--- a/docs/rules/galaxy-version-incorrect.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/galaxy_version_incorrect.md
\ No newline at end of file
diff --git a/docs/rules/galaxy-version-incorrect.md b/docs/rules/galaxy-version-incorrect.md
new file mode 100644
index 0000000..28cc366
--- /dev/null
+++ b/docs/rules/galaxy-version-incorrect.md
@@ -0,0 +1,61 @@
+# galaxy-version-incorrect
+
+This rule checks that the `version` key within `galaxy.yml` is greater than or
+equal to `1.0.0`. This is to follow semantic versioning standards that are
+enforced in the Ansible Automation Platform.
+
+This is an opt-in rule. You must enable it in your Ansible-lint configuration as
+follows:
+
+```yaml
+enable_list:
+  - galaxy-version-incorrect
+```
+
+## Problematic Code
+
+```yaml
+description: "description"
+namespace: "namespace_name"
+name: "collection_name"
+version: "0.0.1" # <- version key is not greater than or equal to '1.0.0'.
+readme: "README.md"
+authors:
+  - "Author1"
+  - "Author2 (https://author2.example.com)"
+  - "Author3 <author3@example.com>"
+dependencies:
+  "other_namespace.collection1": ">=1.0.0"
+  "other_namespace.collection2": ">=2.0.0,<3.0.0"
+  "anderson55.my_collection": "*" # note: "*" selects the highest version available
+license:
+  - "MIT"
+tags:
+  - demo
+  - collection
+repository: "https://www.github.com/my_org/my_collection"
+```
+
+## Correct Code
+
+```yaml
+description: "description"
+namespace: "namespace_name"
+name: "collection_name"
+version: "1.0.0" # <- version key is greater than or equal to '1.0.0'.
+readme: "README.md"
+authors:
+  - "Author1"
+  - "Author2 (https://author2.example.com)"
+  - "Author3 <author3@example.com>"
+dependencies:
+  "other_namespace.collection1": ">=1.0.0"
+  "other_namespace.collection2": ">=2.0.0,<3.0.0"
+  "anderson55.my_collection": "*" # note: "*" selects the highest version available
+license:
+  - "MIT"
+tags:
+  - demo
+  - collection
+repository: "https://www.github.com/my_org/my_collection"
+```

```

Locations:

- `docs/rules/galaxy-version-incorrect.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/galaxy.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/galaxy.md b/docs/rules/galaxy.md
deleted file mode 120000
index 02cebd0..0000000
--- a/docs/rules/galaxy.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/galaxy.md
\ No newline at end of file
diff --git a/docs/rules/galaxy.md b/docs/rules/galaxy.md
new file mode 100644
index 0000000..8db79e2
--- /dev/null
+++ b/docs/rules/galaxy.md
@@ -0,0 +1,120 @@
+# galaxy
+
+This rule identifies if the collection version mentioned in galaxy.yml is ideal
+in terms of the version number being greater than or equal to `1.0.0`.
+
+This rule looks for a changelog file in expected locations, detailed below in
+the Changelog Details section.
+
+This rule checks to see if the `galaxy.yml` file includes one of the required
+tags for certification on Automation Hub. Additional custom tags can be added,
+but one or more of these tags must be present for certification.
+
+The tag list is as follows: `application`, `cloud`,`database`, `infrastructure`,
+`linux`, `monitoring`, `networking`, `security`,`storage`, `tools`, `windows`.
+
+This rule can produce messages such:
+
+- `galaxy[version-missing]` - `galaxy.yaml` should have version tag.
+- `galaxy[version-incorrect]` - collection version should be greater than or
+  equal to `1.0.0`
+- `galaxy[no-changelog]` - collection is missing a changelog file in expected
+  locations.
+- `galaxy[no-runtime]` - Please add a
+  [meta/runtime.yml](https://docs.ansible.com/projects/ansible/latest/dev_guide/developing_collections_structure.html#meta-directory-and-runtime-yml)
+  file.
+- `galaxy[tags]` - `galaxy.yaml` must have one of the required tags:
+  `application`, `cloud`, `database`, `infrastructure`, `linux`, `monitoring`,
+  `networking`, `security`, `storage`, `tools`, `windows`.
+- `galaxy[tags-format]` - `galaxy.yal` tags must be formatted correctly
+  matching regex.
+- `galaxy[tags-length]` - `galaxy.yml` tags character count cannot exceed 64
+  characters in length
+- `galaxy[tags-count]` - `galaxy.yml` tag count cannot exceed 20
+- `galaxy[invalid-dependency-version]` = Invalid collection metadata. Dependency
+  version spec range is invalid
+
+If you want to ignore some of the messages above, you can add any of them to the
+`ignore_list`.
+
+## Problematic code
+
+```yaml
+# galaxy.yml
+---
+name: foo
+namespace: bar
+version: 0.2.3 # <-- collection version should be >= 1.0.0
+authors:
+  - John
+readme: ../README.md
+description: "..."
+```
+
+## Correct code
+
+```yaml
+# galaxy.yml
+---
+name: foo
+namespace: bar
+version: 1.0.0
+authors:
+  - John
+readme: ../README.md
+description: "..."
+```
+
+# Changelog Details
+
+This rule expects a `CHANGELOG.md`, `CHANGELOG.rst`,
+`changelogs/changelog.yaml`, or `changelogs/changelog.yml` file in the
+collection root.
+
+If a `changelogs/changelog.yaml` or `changelogs/changelog.yml` file exists, the
+schema will be checked.
+
+## Minimum required changelog.yaml/changelog.yml file
+
+```yaml
+# changelog.yaml
+---
+releases: {}
+```
+
+# Required Tag Details
+
+## Problematic code
+
+```yaml
+# galaxy.yml
+---
+namespace: bar
+name: foo
+version: 1.0.0
+authors:
+  - John
+readme: ../README.md
+description: "..."
+license:
+  - Apache-2.0
+repository: https://github.com/ORG/REPO_NAME
+```
+
+## Correct code
+
+```yaml
+# galaxy.yml
+---
+namespace: bar
+name: foo
+version: 1.0.0
+authors:
+  - John
+readme: ../README.md
+description: "..."
+license:
+  - Apache-2.0
+repository: https://github.com/ORG/REPO_NAME
+tags: [networking, test_tag, test_tag_2]
+```

```

Locations:

- `docs/rules/galaxy.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/ignore-errors.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/ignore-errors.md b/docs/rules/ignore-errors.md
deleted file mode 120000
index ea5578d..0000000
--- a/docs/rules/ignore-errors.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/ignore_errors.md
\ No newline at end of file
diff --git a/docs/rules/ignore-errors.md b/docs/rules/ignore-errors.md
new file mode 100644
index 0000000..cb17774
--- /dev/null
+++ b/docs/rules/ignore-errors.md
@@ -0,0 +1,61 @@
+# ignore-errors
+
+This rule checks that playbooks do not use the `ignore_errors` directive to ignore all errors.
+Ignoring all errors in a playbook hides actual failures, incorrectly mark tasks as failed, and result in unexpected side effects and behavior.
+
+Instead of using the `ignore_errors: true` directive, you should do the following:
+
+- Ignore errors only when using the `{{ ansible_check_mode }}` variable.
+- Use `register` to register errors.
+- Use `failed_when:` and specify acceptable error conditions.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Run apt-get update
+      ansible.builtin.command: apt-get update
+      ignore_errors: true # <- Ignores all errors, including important failures.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Run apt-get update
+      ansible.builtin.command: apt-get update
+      ignore_errors: "{{ ansible_check_mode }}" # <- Ignores errors in check mode.
+```
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Run apt-get update
+      ansible.builtin.command: apt-get update
+      ignore_errors: true
+      register: ignore_errors_register # <- Stores errors and failures for evaluation.
+```
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Disable apport
+      become: "yes"
+      lineinfile:
+        line: "enabled=0"
+        dest: /etc/default/apport
+        mode: 0644
+        state: present
+      register: default_apport
+      failed_when: default_apport.rc !=0 and not default_apport.rc == 257 # <- Defines conditions that constitute a failure.
+```

```

Locations:

- `docs/rules/ignore-errors.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/inline-env-var.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/inline-env-var.md b/docs/rules/inline-env-var.md
deleted file mode 120000
index 8942b5c..0000000
--- a/docs/rules/inline-env-var.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/inline_env_var.md
\ No newline at end of file
diff --git a/docs/rules/inline-env-var.md b/docs/rules/inline-env-var.md
new file mode 100644
index 0000000..a461b2b
--- /dev/null
+++ b/docs/rules/inline-env-var.md
@@ -0,0 +1,45 @@
+# inline-env-var
+
+This rule checks that playbooks do not set environment variables in the `ansible.builtin.command` module.
+
+You should use the `environment` keyword to set environment variables.
+Using `environment` keeps tasks compatible with `ansible.builtin.command` and
+avoids conflicting with the `command-instead-of-shell` rule.
+
+Use `ansible.builtin.shell` only when the task needs shell features, such as
+variable expansion, pipes, or redirects.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Set environment variable
+      ansible.builtin.command: MY_ENV_VAR=my_value printenv MY_ENV_VAR # <- Sets an environment variable in the command module.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Set environment variable
+      ansible.builtin.command: printenv MY_ENV_VAR
+      environment:
+        MY_ENV_VAR: my_value # <- Sets an environment variable with the environment keyword.
+```
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Expand environment variable with shell
+      ansible.builtin.shell: echo $MY_ENV_VAR # <- Uses shell for variable expansion.
+      environment:
+        MY_ENV_VAR: my_value
+```

```

Locations:

- `docs/rules/inline-env-var.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/internal-error.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/internal-error.md b/docs/rules/internal-error.md
deleted file mode 120000
index 8287685..0000000
--- a/docs/rules/internal-error.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/_internal/internal_error.md
\ No newline at end of file
diff --git a/docs/rules/internal-error.md b/docs/rules/internal-error.md
new file mode 100644
index 0000000..8db5e5e
--- /dev/null
+++ b/docs/rules/internal-error.md
@@ -0,0 +1,43 @@
+# internal-error
+
+This error can also be caused by internal bugs but also by custom rules.
+Instead of just stopping tool execution, we generate the errors and continue
+processing other files. This allows users to add this rule to their `warn_list`
+until the root cause is fixed.
+
+Keep in mind that once an `internal-error` is found on a specific file, no
+other rules will be executed on that same file.
+
+In almost all cases you will see more detailed information regarding the
+original error or runtime exception that triggered this rule.
+
+If these files are broken on purpose, like some test fixtures, you need to add
+them to the `exclude_paths`.
+
+## Problematic code
+
+```yaml
+---
+- name: Some title {{ # <-- Ansible will not load this invalid jinja template
+  hosts: localhost
+  tasks: []
+```
+
+## Correct code
+
+```yaml
+---
+- name: Some title
+  hosts: localhost
+  tasks: []
+```
+
+## ERROR! No hosts matched the subscripted pattern
+
+If you see this error, it means that you tried to index a host group variable
+that is using an index above its size.
+
+Instead of doing something like `hosts: all[1]` which assumes that you have
+at least two hosts in your current inventory, you better write something like
+`hosts: "{{ all[1] | default([]) }}`, which is safe and do not produce runtime
+errors. Use safe fallbacks to make your code more resilient.

```

Locations:

- `docs/rules/internal-error.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/jinja-template-extension.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/jinja-template-extension.md b/docs/rules/jinja-template-extension.md
deleted file mode 120000
index cd3b9e5..0000000
--- a/docs/rules/jinja-template-extension.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/jinja_template_extension.md
\ No newline at end of file
diff --git a/docs/rules/jinja-template-extension.md b/docs/rules/jinja-template-extension.md
new file mode 100644
index 0000000..37567d9
--- /dev/null
+++ b/docs/rules/jinja-template-extension.md
@@ -0,0 +1,49 @@
+# jinja-template-extension
+
+This rule checks that files used with `ansible.builtin.template` have a
+`.j2` extension.
+
+Naming template source files with a `.j2` suffix provides several benefits:
+
+- **Editor support**: Editors can apply Jinja2 syntax highlighting
+  automatically based on the file extension.
+- **Clear intent**: Developers can immediately distinguish template files
+  from static files in the `templates/` directory.
+- **Convention**: The `.j2` extension is the widely adopted community
+  convention for Ansible template files.
+
+This is an opt-in rule.
+You must enable it in your Ansible-lint configuration as follows:
+
+```yaml
+enable_list:
+  - jinja-template-extension
+```
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Deploy config
+      ansible.builtin.template:
+        src: httpd.conf # <- Missing .j2 extension.
+        dest: /etc/httpd/conf/httpd.conf
+        mode: "0644"
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Deploy config
+      ansible.builtin.template:
+        src: httpd.conf.j2 # <- Proper .j2 extension.
+        dest: /etc/httpd/conf/httpd.conf
+        mode: "0644"
+```

```

Locations:

- `docs/rules/jinja-template-extension.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/jinja.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/jinja.md b/docs/rules/jinja.md
deleted file mode 120000
index 6f5fc6e..0000000
--- a/docs/rules/jinja.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/jinja.md
\ No newline at end of file
diff --git a/docs/rules/jinja.md b/docs/rules/jinja.md
new file mode 100644
index 0000000..e4720d7
--- /dev/null
+++ b/docs/rules/jinja.md
@@ -0,0 +1,59 @@
+# jinja
+
+This rule can report problems related to jinja2 string templates. The current
+version can report:
+
+- `jinja[spacing]` when there are no spaces between variables
+  and operators, including filters, like `{{ var_name | filter }}`. This
+  improves readability and makes it less likely to introduce typos.
+- `jinja[invalid]` when the jinja2 template is invalid, like `{{ {{ '1' }} }}`,
+  which would result in a runtime error if you try to use it with Ansible, even
+  if it does pass the Ansible syntax check.
+
+As jinja2 syntax is closely following Python one we aim to follow
+[black](https://black.readthedocs.io/en/stable/) formatting rules. If you are
+curious how black would reformat a small snippet feel free to visit
+[online black formatter](https://black.vercel.app/) site. Keep in mind to not
+include the entire jinja2 template, so instead of `{{ 1+2==3 }}`, do paste
+only `1+2==3`.
+
+In ansible, `changed_when`, `failed_when`, `until`, `when` are considered to
+use implicit jinja2 templating, meaning that they do not require `{{ }}`. Our
+rule will suggest the removal of the braces for these fields.
+
+## Problematic code
+
+```yaml
+---
+- name: Some task
+  vars:
+    foo: "{{some|dict2items}}" # <-- jinja[spacing]
+    bar: "{{ & }}" # <-- jinja[invalid]
+  when: "{{ foo | bool }}" # <-- jinja[spacing] - 'when' has implicit templating
+```
+
+## Correct code
+
+```yaml
+---
+- name: Some task
+  vars:
+    foo: "{{ some | dict2items }}"
+    bar: "{{ '&' }}"
+  when: foo | bool
+```
+
+## Current limitations
+
+In its current form, this rule presents the following limitations:
+
+- Jinja2 blocks that have newlines in them will not be reformatted because we
+  consider that the user deliberately wanted to format them in a particular way.
+- Jinja2 blocks that use tilde as a binary operation are ignored because black
+  does not support tilde as a binary operator. Example: `{{ a ~ b }}`.
+- Jinja2 blocks that use dot notation with numbers are ignored because python
+  and black do not allow it. Example: `{{ foo.0.bar }}`
+
+!!! note
+
+    This rule can be automatically fixed using [`--fix`](../autofix.md) option.

```

Locations:

- `docs/rules/jinja.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/key-order.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/key-order.md b/docs/rules/key-order.md
deleted file mode 120000
index 929faa6..0000000
--- a/docs/rules/key-order.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/key_order.md
\ No newline at end of file
diff --git a/docs/rules/key-order.md b/docs/rules/key-order.md
new file mode 100644
index 0000000..bcef36a
--- /dev/null
+++ b/docs/rules/key-order.md
@@ -0,0 +1,67 @@
+# key-order
+
+This rule recommends reordering key names in ansible content to make
+code easier to maintain and less prone to errors.
+
+Here are some examples of common ordering checks done for tasks and handlers:
+
+- `name` must always be the first key for plays, tasks and handlers
+- on tasks, the `block`, `rescue` and `always` keys must be the last keys,
+  as this would avoid accidental miss-indentation errors between the last task
+  and the parent level.
+
+## Problematic code
+
+```yaml
+---
+- hosts: localhost
+  name: This is a playbook # <-- name key should be the first one
+  tasks:
+    - name: A block
+      block:
+        - name: Display a message
+          debug:
+            msg: "Hello world!"
+      when: true # <-- when key should be before block
+```
+
+## Correct code
+
+```yaml
+---
+- name: This is a playbook
+  hosts: localhost
+  tasks:
+    - name: A block
+      when: true
+      block:
+        - name: Display a message
+          debug:
+            msg: "Hello world!"
+```
+
+## Reasoning
+
+Making decisions about the optimal order of keys for ansible tasks or plays is
+no easy task, as we had a huge number of combinations to consider. This is also
+the reason why we started with a minimal sorting rule (name to be the first),
+and aimed to gradually add more fields later, and only when we find the proofs
+that one approach is likely better than the other.
+
+### Why I no longer can put `when` after a `block`?
+
+Try to remember that in real life, `block/rescue/always` have the habit to
+grow due to the number of tasks they host inside, making them exceed what a single screen. This would move the `when` task further away from the rest of the task properties. A `when` from the last task inside the block can
+easily be confused as being at the block level, or the reverse. When tasks are
+moved from one location to another, there is a real risk of moving the block
+level when with it.
+
+By putting the `when` before the `block`, we avoid that kind of risk. The same risk applies to any simple property at the task level, so that is why
+we concluded that the block keys must be the last ones.
+
+Another common practice was to put `tags` as the last property. Still, for the
+same reasons, we decided that they should not be put after block keys either.
+
+!!! note
+
+    This rule can be automatically fixed using [`--fix`](../autofix.md) option.

```

Locations:

- `docs/rules/key-order.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/latest.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/latest.md b/docs/rules/latest.md
deleted file mode 120000
index 6280f1a..0000000
--- a/docs/rules/latest.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/latest.md
\ No newline at end of file
diff --git a/docs/rules/latest.md b/docs/rules/latest.md
new file mode 100644
index 0000000..1b20432
--- /dev/null
+++ b/docs/rules/latest.md
@@ -0,0 +1,43 @@
+# latest
+
+The `latest` rule checks that module arguments like those used for source
+control checkout do not have arguments that might generate different results
+based on context.
+
+This more generic rule replaced two older rules named `git-latest` and
+`hg-latest`.
+
+We are aware that there are genuine cases where getting the tip of the main
+branch is not accidental. For these cases, just add a comment such as
+`# noqa: latest` to the same line to prevent it from triggering.
+
+## Possible errors messages:
+
+- `latest[git]`
+- `latest[hg]`
+
+## Problematic code
+
+```yaml
+---
+- name: Example for `latest` rule
+  hosts: localhost
+  tasks:
+    - name: Risky use of git module
+      ansible.builtin.git:
+        repo: "https://github.com/ansible/ansible-lint"
+        version: HEAD # <-- HEAD value is triggering the rule
+```
+
+## Correct code
+
+```yaml
+---
+- name: Example for `latest` rule
+  hosts: localhost
+  tasks:
+    - name: Safe use of git module
+      ansible.builtin.git:
+        repo: "https://github.com/ansible/ansible-lint"
+        version: abcd1234... # <-- that is safe
+```

```

Locations:

- `docs/rules/latest.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/literal-compare.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/literal-compare.md b/docs/rules/literal-compare.md
deleted file mode 120000
index 4a7ab23..0000000
--- a/docs/rules/literal-compare.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/literal_compare.md
\ No newline at end of file
diff --git a/docs/rules/literal-compare.md b/docs/rules/literal-compare.md
new file mode 100644
index 0000000..5e25394
--- /dev/null
+++ b/docs/rules/literal-compare.md
@@ -0,0 +1,32 @@
+# literal-compare
+
+This rule checks for literal comparison with the `when` clause.
+Literal comparison, like `when: var == True`, is unnecessarily complex.
+Use `when: var` to keep your playbooks simple.
+
+Similarly, a check like `when: var != True` or `when: var == False`
+should be replaced with `when: not var`.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Print environment variable to stdout
+      ansible.builtin.command: echo $MY_ENV_VAR
+      when: ansible_os_family == True # <- Adds complexity to your playbook.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Print environment variable to stdout
+      ansible.builtin.command: echo $MY_ENV_VAR
+      when: ansible_os_family # <- Keeps your playbook simple.
+```

```

Locations:

- `docs/rules/literal-compare.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/load-failure.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/load-failure.md b/docs/rules/load-failure.md
deleted file mode 120000
index 38a66a6..0000000
--- a/docs/rules/load-failure.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/_internal/load-failure.md
\ No newline at end of file
diff --git a/docs/rules/load-failure.md b/docs/rules/load-failure.md
new file mode 100644
index 0000000..f88bfa9
--- /dev/null
+++ b/docs/rules/load-failure.md
@@ -0,0 +1,17 @@
+# load-failure
+
+"Linter failed to process a file, possible invalid file. Possible reasons:
+
+- contains unsupported encoding (only UTF-8 is supported)
+- not an Ansible file
+- it contains some unsupported custom YAML objects (`!!` prefix)
+- it was not able to decrypt an inline `!vault` block.
+
+This violation **is not** skippable, so it cannot be added to the `warn_list` or
+the `skip_list`. If a vault decryption issue cannot be avoided, the offending
+file can be added to `exclude_paths` configuration.
+
+Possible errors codes:
+
+- `load-failure[not-found]` - Indicates that one argument file or folder was not
+  found on disk.

```

Locations:

- `docs/rules/load-failure.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/loop-var-prefix.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/loop-var-prefix.md b/docs/rules/loop-var-prefix.md
deleted file mode 120000
index 6cebf6a..0000000
--- a/docs/rules/loop-var-prefix.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/loop_var_prefix.md
\ No newline at end of file
diff --git a/docs/rules/loop-var-prefix.md b/docs/rules/loop-var-prefix.md
new file mode 100644
index 0000000..5d1b9b0
--- /dev/null
+++ b/docs/rules/loop-var-prefix.md
@@ -0,0 +1,78 @@
+# loop-var-prefix
+
+This rule avoids conflicts with nested looping tasks by enforcing an individual
+variable name in loops. Ansible defaults to `item` as the loop variable. You can
+use `loop_var` to rename it. Optionally require a prefix on the variable name.
+The prefix can be configured via the `<loop_var_prefix>` setting.
+
+This rule can produce the following messages:
+
+- `loop-var-prefix[missing]` - Replace any unsafe implicit `item` loop variable
+  by adding `loop_var: <variable_name>...`.
+- `loop-var-prefix[wrong]` - Ensure the loop variable starts with
+  `<loop_var_prefix>`.
+
+This rule originates from the [Naming parameters section of Ansible Best
+Practices guide][cop314].
+
+## Settings
+
+You can change the behavior of this rule by overriding its default regular
+expression used to check loop variable naming. Keep in mind that the `{role}`
+part is replaced with the inferred role name when applicable.
+
+```yaml
+# .ansible-lint
+loop_var_prefix: "^(__|{role}_)"
+```
+
+This is an opt-in rule. You must enable it in your Ansible-lint configuration as
+follows:
+
+```yaml
+enable_list:
+  - loop-var-prefix
+```
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Does not set a variable name for loop variables.
+      ansible.builtin.debug:
+        var: item # <- When in a nested loop, "item" is ambiguous
+      loop:
+        - foo
+        - bar
+    - name: Sets a variable name that doesn't start with <loop_var_prefix>.
+      ansible.builtin.debug:
+        var: zz_item
+      loop:
+        - foo
+        - bar
+      loop_control:
+        loop_var: zz_item # <- zz is not the role name so the prefix is wrong
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Sets a unique variable_name with role as prefix for loop variables.
+      ansible.builtin.debug:
+        var: myrole_item
+      loop:
+        - foo
+        - bar
+      loop_control:
+        loop_var: myrole_item # <- Unique variable name with role as prefix
+```
+
+[cop314]:
+  https://redhat-cop.github.io/automation-good-practices/#_naming_parameters

```

Locations:

- `docs/rules/loop-var-prefix.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/meta-incorrect.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/meta-incorrect.md b/docs/rules/meta-incorrect.md
deleted file mode 120000
index 34c1891..0000000
--- a/docs/rules/meta-incorrect.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/meta_incorrect.md
\ No newline at end of file
diff --git a/docs/rules/meta-incorrect.md b/docs/rules/meta-incorrect.md
new file mode 100644
index 0000000..b1e8793
--- /dev/null
+++ b/docs/rules/meta-incorrect.md
@@ -0,0 +1,32 @@
+# meta-incorrect
+
+This rule checks role metadata for fields with undefined or default values.
+Always set appropriate values for the following metadata fields in the `meta/main.yml` file:
+
+- `author`
+- `description`
+- `company`
+- `license`
+
+## Problematic Code
+
+```yaml
+---
+# Metadata fields for the role contain default values.
+galaxy_info:
+  author: your name
+  description: your role description
+  company: your company (optional)
+  license: license (GPL-2.0-or-later, MIT, etc)
+```
+
+## Correct Code
+
+```yaml
+---
+galaxy_info:
+  author: Leroy Jenkins
+  description: This role will set you free.
+  company: Red Hat
+  license: Apache
+```

```

Locations:

- `docs/rules/meta-incorrect.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/meta-no-tags.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/meta-no-tags.md b/docs/rules/meta-no-tags.md
deleted file mode 120000
index b103c57..0000000
--- a/docs/rules/meta-no-tags.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/meta_no_tags.md
\ No newline at end of file
diff --git a/docs/rules/meta-no-tags.md b/docs/rules/meta-no-tags.md
new file mode 100644
index 0000000..9518549
--- /dev/null
+++ b/docs/rules/meta-no-tags.md
@@ -0,0 +1,22 @@
+# meta-no-tags
+
+This rule checks role metadata for tags with special characters.
+Always use lowercase numbers and letters for tags in the `meta/main.yml` file.
+
+## Problematic Code
+
+```yaml
+---
+# Metadata tags contain upper-case letters and special characters.
+galaxy_info:
+  galaxy_tags: [MyTag#1, MyTag&^-]
+```
+
+## Correct Code
+
+```yaml
+---
+# Metadata tags contain only lowercase letters and numbers.
+galaxy_info:
+  galaxy_tags: [mytag1, mytag2]
+```

```

Locations:

- `docs/rules/meta-no-tags.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/meta-runtime.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/meta-runtime.md b/docs/rules/meta-runtime.md
deleted file mode 120000
index 82db95a..0000000
--- a/docs/rules/meta-runtime.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/meta_runtime.md
\ No newline at end of file
diff --git a/docs/rules/meta-runtime.md b/docs/rules/meta-runtime.md
new file mode 100644
index 0000000..6f46888
--- /dev/null
+++ b/docs/rules/meta-runtime.md
@@ -0,0 +1,52 @@
+# meta-runtime
+
+This rule checks the meta/runtime.yml `requires_ansible` key against the list of
+currently supported versions of ansible-core.
+
+This rule can produce messages such as:
+
+- `meta-runtime[unsupported-version]` - `requires_ansible` key must refer to a
+  currently supported version such as: >=2.15.0, >=2.16.0, >=2.17.0, >=2.18.0
+- `meta-runtime[invalid-version]` - `requires_ansible` is not a valid
+  requirement specification
+
+Please note that the linter will allow only a full version of Ansible such
+`2.16.0` and not allow their short form, like `2.16`. This is a safety measure
+for asking authors to mention an explicit version that they tested with. Over
+the years we spotted multiple problems caused by the use of the short versions,
+users ended up trying an outdated version that was never tested against by the
+collection maintainer.
+
+## Problematic code
+
+```yaml
+# runtime.yml
+---
+requires_ansible: ">=2.9"
+```
+
+```yaml
+# runtime.yml
+---
+requires_ansible: "2.17"
+```
+
+## Correct code
+
+```yaml
+# runtime.yml
+---
+requires_ansible: ">=2.17.0"
+```
+
+## Configuration
+
+In addition to the internal list of supported Ansible versions, users can
+configure additional values. This allows those that want to maintain content
+that requires a version of ansible-core that is already out of support.
+
+```yaml
+# Also recognize these versions of Ansible as supported:
+supported_ansible_also:
+  - "2.14"
+```

```

Locations:

- `docs/rules/meta-runtime.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/meta-video-links.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/meta-video-links.md b/docs/rules/meta-video-links.md
deleted file mode 120000
index 176559d..0000000
--- a/docs/rules/meta-video-links.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/meta_video_links.md
\ No newline at end of file
diff --git a/docs/rules/meta-video-links.md b/docs/rules/meta-video-links.md
new file mode 100644
index 0000000..c3f051b
--- /dev/null
+++ b/docs/rules/meta-video-links.md
@@ -0,0 +1,36 @@
+# meta-video-links
+
+This rule checks formatting for video links in metadata. Always use dictionaries
+for items in the `meta/main.yml` file.
+
+Items in the `video_links` section must be in a dictionary and use the following
+keys:
+
+- `url`
+- `title`
+
+The value of the `url` key must be a shared link from YouTube, Vimeo, or Google
+Drive.
+
+## Problematic Code
+
+```yaml
+---
+galaxy_info:
+  video_links:
+    - https://www.youtube.com/watch?v=aWmRepTSFKs&feature=youtu.be # <- Does not use the url key.
+    - my_bad_key: https://www.youtube.com/watch?v=aWmRepTSFKs&feature=youtu.be # <- Uses an unsupported key.
+      title: Incorrect key.
+    - url: www.acme.com/vid # <- Uses an unsupported url format.
+      title: Incorrect url format.
+```
+
+## Correct Code
+
+```yaml
+---
+galaxy_info:
+  video_links:
+    - url: https://www.youtube.com/watch?v=aWmRepTSFKs&feature=youtu.be # <- Uses a supported shared link with the url key.
+      title: Correctly formatted video link.
+```

```

Locations:

- `docs/rules/meta-video-links.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/name.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/name.md b/docs/rules/name.md
deleted file mode 120000
index 213f924..0000000
--- a/docs/rules/name.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/name.md
\ No newline at end of file
diff --git a/docs/rules/name.md b/docs/rules/name.md
new file mode 100644
index 0000000..0625eaa
--- /dev/null
+++ b/docs/rules/name.md
@@ -0,0 +1,79 @@
+# name
+
+This rule identifies several problems related to the naming of tasks and plays.
+This is important because these names are the primary way to **identify** and
+**document** executed operations on the console, logs or web interface.
+
+This rule can produce messages as:
+
+- `name[casing]` - All names should start with an uppercase letter for languages
+  that support it.
+- `name[missing]` - All tasks should be named.
+- `name[play]` - All plays should be named.
+- `name[prefix]` - Prefix task names in sub-tasks files. (opt-in)
+- `name[template]` - Jinja templates should only be at the end of 'name'. This
+  helps with the identification of tasks inside the source code when they fail.
+  The use of templating inside `name` keys is discouraged as there are multiple
+  cases where the rendering of the name template is not possible.
+- `name[unique]` - All task names within a single play should be unique.
+
+If you want to ignore some of the messages above, you can add any of them to the
+`skip_list`.
+
+## name[unique]
+
+This check ensures that every task name is unique within the same play. This includes tasks defined in the `pre_tasks`, `tasks`, `post_tasks`, and `handlers` sections. Having unique names is crucial for reliably using features like `--start-at-task` and makes playbook execution easier to follow and debug.
+
+## name[prefix]
+
+This rule applies only to included task files that are not named `main.yml` or
+are embedded within subdirectories. It suggests adding the stems of the file
+path as a prefix to the task name.
+
+For example, if you have a task named `Restart server` inside a file named
+`tasks/deploy.yml`, this rule suggests renaming it to `deploy | Restart server`,
+so it would be easier to identify where it comes from. If the file was named
+`tasks/main.yml`, then the rule would have no effect.
+
+For task files that are embedded within subdirectories, these subdirectories
+will also be appended as part of the prefix. For example, if you have a task
+named `Terminate server` inside a file named `tasks/foo/destroy.yml`, this rule
+suggests renaming it to `foo | destroy | Terminate server`. If the file was
+named `tasks/foo/main.yml` then the rule would recommend renaming the task to
+`foo | main | Terminate server`.
+
+For the moment, this sub-rule is just an **opt-in**, so you need to add it to
+your `enable_list` to activate it.
+
+!!! note
+
+    This rule was designed by [Red Hat Community of Practice](https://redhat-cop.github.io/automation-good-practices/#_prefix_task_names_in_sub_tasks_files_of_roles). The reasoning behind it being
+    that in a complex roles or playbooks with multiple (sub-)tasks file, it becomes
+    difficult to understand which task belongs to which file. Adding a prefix, in
+    combination with the role’s name automatically added by Ansible, makes it a
+    lot easier to follow and troubleshoot a role play.
+
+## Problematic code
+
+```yaml
+---
+- hosts: localhost # <-- playbook name[play]
+  tasks:
+    - name: create placeholder file # <-- name[casing] due lack of capital letter
+      ansible.builtin.command: touch /tmp/.placeholder
+```
+
+## Correct code
+
+```yaml
+---
+- name: Play for creating placeholder
+  hosts: localhost
+  tasks:
+    - name: Create placeholder file
+      ansible.builtin.command: touch /tmp/.placeholder
+```
+
+!!! note
+
+    `name[casing]` can be automatically fixed using [`--fix`](../autofix.md) option.

```

Locations:

- `docs/rules/name.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/no-changed-when.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/no-changed-when.md b/docs/rules/no-changed-when.md
deleted file mode 120000
index e821c77..0000000
--- a/docs/rules/no-changed-when.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/no_changed_when.md
\ No newline at end of file
diff --git a/docs/rules/no-changed-when.md b/docs/rules/no-changed-when.md
new file mode 100644
index 0000000..b7a50bd
--- /dev/null
+++ b/docs/rules/no-changed-when.md
@@ -0,0 +1,49 @@
+# no-changed-when
+
+This rule checks that tasks return changes to results or conditions. Unless
+tasks only read information, you should ensure that they return changes in the
+following ways:
+
+- Register results or conditions and use the `changed_when` clause.
+- Use the `creates` or `removes` argument.
+
+You should always use the `changed_when` clause on tasks that do not naturally
+detect if a change has occurred or not. Some of the most common examples are
+[shell] and [command] modules, which run arbitrary commands.
+
+One very common workaround is to use a boolean value like `changed_when: false`
+if the task never changes anything or `changed_when: true` if it always changes
+something, but you can also use any expressions, including ones that use the
+registered result of a task, like in our example below.
+
+This rule also applies to handlers, not only to tasks because they are also
+tasks.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Does not handle any output or return codes
+      ansible.builtin.command: cat {{ my_file | quote }} # <- Does not handle the command output.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Handle shell output with return code
+      ansible.builtin.command: cat {{ my_file | quote }}
+      register: my_output # <- Registers the command output.
+      changed_when: my_output.rc != 0 # <- Uses the return code to define when the task has changed.
+```
+
+[shell]:
+  https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/shell_module.html
+[command]:
+  https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/command_module.html

```

Locations:

- `docs/rules/no-changed-when.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/no-free-form.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/no-free-form.md b/docs/rules/no-free-form.md
deleted file mode 120000
index ee80943..0000000
--- a/docs/rules/no-free-form.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/no_free_form.md
\ No newline at end of file
diff --git a/docs/rules/no-free-form.md b/docs/rules/no-free-form.md
new file mode 100644
index 0000000..6ef692f
--- /dev/null
+++ b/docs/rules/no-free-form.md
@@ -0,0 +1,62 @@
+# no-free-form
+
+This rule identifies any use of
+[free-form](https://docs.ansible.com/projects/ansible/latest/index.html#action-shorthand)
+module calling syntax and asks for switching to the full syntax.
+
+**Free-form** syntax, also known as **inline** or **shorthand**, can produce
+subtle bugs. It can also prevent editors and IDEs from providing feedback,
+autocomplete and validation for the edited line.
+
+!!! note
+
+    As long you just pass a YAML string that contains a `=` character inside as the
+    parameter to the action module name, we consider this as using free-form syntax.
+    Be sure you pass a dictionary to the module, so the free-form parsing is never
+    triggered.
+
+As `raw` module only accepts free-form, we trigger `no-free-form[raw]` only if
+we detect the presence of `executable=` inside raw calls. We advise the explicit
+use of `args:` for configuring the executable to be run.
+
+This rule can produce messages as:
+
+- `no-free-form` - Free-form syntax is discouraged.
+- `no-free-form[raw-non-string]` - Passing a non-string value to `raw` module is
+  neither documented nor supported.
+
+## Problematic code
+
+```yaml
+---
+- name: Example with discouraged free-form syntax
+  hosts: localhost
+  tasks:
+    - name: Create a placeholder file
+      ansible.builtin.command: chdir=/tmp touch foo # <-- don't use free-form
+    - name: Use raw to echo
+      ansible.builtin.raw: executable=/bin/bash echo foo # <-- don't use executable=
+      changed_when: false
+```
+
+## Correct code
+
+```yaml
+---
+- name: Example that avoids free-form syntax
+  hosts: localhost
+  tasks:
+    - name: Create a placeholder file
+      ansible.builtin.command:
+        cmd: touch foo # <-- ansible will not touch it
+        chdir: /tmp
+    - name: Use raw to echo
+      ansible.builtin.raw: echo foo
+      args:
+        executable: /bin/bash # <-- explicit is better
+      changed_when: false
+```
+
+!!! note
+
+    This rule can be automatically fixed using [`--fix`](../autofix.md) option.

```

Locations:

- `docs/rules/no-free-form.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/no-handler.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/no-handler.md b/docs/rules/no-handler.md
deleted file mode 120000
index 1b690c6..0000000
--- a/docs/rules/no-handler.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/no_handler.md
\ No newline at end of file
diff --git a/docs/rules/no-handler.md b/docs/rules/no-handler.md
new file mode 100644
index 0000000..904359f
--- /dev/null
+++ b/docs/rules/no-handler.md
@@ -0,0 +1,55 @@
+# no-handler
+
+This rule checks for the correct handling of changes to results or conditions.
+
+If a task has a `when: result.changed` condition, it effectively acts as a
+[handler](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_handlers.html#handlers).
+The recommended approach is to use `notify` and move tasks to `handlers`.
+If necessary you can silence the rule by add a `# noqa: no-handler` comment at the end of the line.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example of no-handler rule
+  hosts: localhost
+  tasks:
+    - name: Register result of a task
+      ansible.builtin.copy:
+        dest: "/tmp/placeholder"
+        content: "Ansible made this!"
+        mode: 0600
+      register: result # <-- Registers the result of the task.
+    - name: Second command to run
+      ansible.builtin.debug:
+        msg: The placeholder file was modified!
+      when: result.changed # <-- Triggers the no-handler rule.
+```
+
+```yaml
+---
+# Optionally silences the rule.
+when: result.changed # noqa: no-handler
+```
+
+## Correct Code
+
+The following code includes the same functionality as the problematic code without recording a `result` variable.
+
+```yaml
+---
+- name: Example of no-handler rule
+  hosts: localhost
+  tasks:
+    - name: Register result of a task
+      ansible.builtin.copy:
+        dest: "/tmp/placeholder"
+        content: "Ansible made this!"
+        mode: 0600
+      notify:
+        - Second command to run # <-- Handler runs only when the file changes.
+  handlers:
+    - name: Second command to run
+      ansible.builtin.debug:
+        msg: The placeholder file was modified!
+```

```

Locations:

- `docs/rules/no-handler.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/no-jinja-when.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/no-jinja-when.md b/docs/rules/no-jinja-when.md
deleted file mode 120000
index d2f9453..0000000
--- a/docs/rules/no-jinja-when.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/no_jinja_when.md
\ No newline at end of file
diff --git a/docs/rules/no-jinja-when.md b/docs/rules/no-jinja-when.md
new file mode 100644
index 0000000..5a2c736
--- /dev/null
+++ b/docs/rules/no-jinja-when.md
@@ -0,0 +1,36 @@
+# no-jinja-when
+
+This rule checks conditional statements for Jinja expressions in curly brackets `{{ }}`.
+Ansible processes conditionals statements that use the `when`, `failed_when`, and `changed_when` clauses as Jinja expressions.
+
+An Ansible rule is to always use `{{ }}` except with `when` keys.
+Using `{{ }}` in conditionals creates a nested expression, which is an Ansible
+anti-pattern and does not produce expected results.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Shut down Debian systems
+      ansible.builtin.command: /sbin/shutdown -t now
+      when: "{{ ansible_facts['os_family'] == 'Debian' }}" # <- Nests a Jinja expression in a conditional statement.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Shut down Debian systems
+      ansible.builtin.command: /sbin/shutdown -t now
+      when: ansible_facts['os_family'] == "Debian" # <- Uses facts in a conditional statement.
+```
+
+!!! note
+
+    This rule can be automatically fixed using [`--fix`](../autofix.md) option.

```

Locations:

- `docs/rules/no-jinja-when.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/no-log-password.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/no-log-password.md b/docs/rules/no-log-password.md
deleted file mode 120000
index ac5e869..0000000
--- a/docs/rules/no-log-password.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/no_log_password.md
\ No newline at end of file
diff --git a/docs/rules/no-log-password.md b/docs/rules/no-log-password.md
new file mode 100644
index 0000000..3cf72a8
--- /dev/null
+++ b/docs/rules/no-log-password.md
@@ -0,0 +1,57 @@
+# no-log-password
+
+This rule ensures playbooks do not write passwords to logs when using loops.
+Always set the `no_log: true` attribute to protect sensitive data.
+
+While most Ansible modules mask sensitive data, using secrets inside a loop can result in those secrets being logged.
+Explicitly adding `no_log: true` prevents accidentally exposing secrets.
+
+This is an opt-in rule.
+You must enable it in your Ansible-lint configuration as follows:
+
+```yaml
+enable_list:
+  - no-log-password
+```
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Log user passwords
+      ansible.builtin.user:
+        name: john_doe
+        comment: John Doe
+        uid: 1040
+        group: admin
+        password: "{{ item }}"
+      with_items:
+        - wow
+      no_log: false # <- Sets the no_log attribute to false.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Do not log user passwords
+      ansible.builtin.user:
+        name: john_doe
+        comment: John Doe
+        uid: 1040
+        group: admin
+        password: "{{ item }}"
+      with_items:
+        - wow
+      no_log: true # <- Sets the no_log attribute to a non-false value.
+```
+
+!!! note
+
+    This rule can be automatically fixed using [`--fix`](../autofix.md) option.

```

Locations:

- `docs/rules/no-log-password.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/no-prompting.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/no-prompting.md b/docs/rules/no-prompting.md
deleted file mode 120000
index 49b3d4b..0000000
--- a/docs/rules/no-prompting.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/no_prompting.md
\ No newline at end of file
diff --git a/docs/rules/no-prompting.md b/docs/rules/no-prompting.md
new file mode 100644
index 0000000..7e525c8
--- /dev/null
+++ b/docs/rules/no-prompting.md
@@ -0,0 +1,35 @@
+# no-prompting
+
+This rule checks for `vars_prompt` or the `ansible.builtin.pause` module in playbooks.
+You should enable this rule to ensure that playbooks can run unattended and in CI/CD pipelines.
+
+This is an opt-in rule.
+You must enable it in your Ansible-lint configuration as follows:
+
+```yaml
+enable_list:
+  - no-prompting
+```
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  vars_prompt: # <- Prompts the user to input credentials.
+    - name: username
+      prompt: What is your username?
+      private: false
+
+    - name: password
+      prompt: What is your password?
+  tasks:
+    - name: Pause for 5 minutes
+      ansible.builtin.pause:
+        minutes: 5 # <- Pauses playbook execution for a set period of time.
+```
+
+## Correct Code
+
+Correct code for this rule is to omit `vars_prompt` and the `ansible.builtin.pause` module from your playbook.

```

Locations:

- `docs/rules/no-prompting.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/no-relative-paths.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/no-relative-paths.md b/docs/rules/no-relative-paths.md
deleted file mode 120000
index 6fc7d42..0000000
--- a/docs/rules/no-relative-paths.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/no_relative_paths.md
\ No newline at end of file
diff --git a/docs/rules/no-relative-paths.md b/docs/rules/no-relative-paths.md
new file mode 100644
index 0000000..16dd2c4
--- /dev/null
+++ b/docs/rules/no-relative-paths.md
@@ -0,0 +1,94 @@
+# no-relative-paths
+
+This rule checks for relative paths in the `ansible.builtin.copy` and
+`ansible.builtin.template` modules.
+
+Relative paths in a task most often direct Ansible to remote files and
+directories on managed nodes. In the `ansible.builtin.copy` and
+`ansible.builtin.template` modules, the `src` argument refers to local files and
+directories on the control node.
+
+The recommended locations to store files are as follows:
+
+- Use the `files/` folder in the playbook or role directory for the `copy`
+  module.
+- Use the `templates/` folder in the playbook or role directory for the
+  `template` module.
+
+These folders allow you to omit the path or use a sub-folder when specifying
+files with the `src` argument.
+
+!!! note
+
+    If resources are outside your Ansible playbook or role directory you should use an absolute path with the `src` argument.
+
+!!! warning
+
+    Do not store resources at the same directory level as your Ansible playbook or tasks files.
+    Doing this can result in disorganized projects and cause user confusion when distinguishing between resources of the same type, such as YAML.
+
+See
+[task paths](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbook_pathing.html#task-paths)
+in the Ansible documentation for more information.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Template a file to /etc/file.conf
+      ansible.builtin.template:
+        src: ../my_templates/foo.j2 # <- Uses a relative path in the src argument.
+        dest: /etc/file.conf
+        owner: bin
+        group: wheel
+        mode: "0644"
+```
+
+```yaml
+- name: Example playbook
+  hosts: all
+  vars:
+    source_path: ../../my_templates/foo.j2 # <- Sets a variable to a relative path.
+  tasks:
+    - name: Copy a file to /etc/file.conf
+      ansible.builtin.copy:
+        src: "{{ source_path }}" # <- Uses the variable in the src argument.
+        dest: /etc/foo.conf
+        owner: foo
+        group: foo
+        mode: "0644"
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Template a file to /etc/file.conf
+      ansible.builtin.template:
+        src: foo.j2 # <- Uses a path from inside templates/ directory.
+        dest: /etc/file.conf
+        owner: bin
+        group: wheel
+        mode: "0644"
+```
+
+```yaml
+- name: Example playbook
+  hosts: all
+  vars:
+    source_path: foo.j2 # <- Uses a path from inside files/ directory.
+  tasks:
+    - name: Copy a file to /etc/file.conf
+      ansible.builtin.copy:
+        src: "{{ source_path }}" # <- Uses the variable in the src argument.
+        dest: /etc/foo.conf
+        owner: foo
+        group: foo
+        mode: "0644"
+```

```

Locations:

- `docs/rules/no-relative-paths.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/no-same-owner.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/no-same-owner.md b/docs/rules/no-same-owner.md
deleted file mode 120000
index 6367a7a..0000000
--- a/docs/rules/no-same-owner.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/no_same_owner.md
\ No newline at end of file
diff --git a/docs/rules/no-same-owner.md b/docs/rules/no-same-owner.md
new file mode 100644
index 0000000..350a3d4
--- /dev/null
+++ b/docs/rules/no-same-owner.md
@@ -0,0 +1,55 @@
+# no-same-owner
+
+This rule checks that the owner and group do not transfer across hosts.
+
+In many cases the owner and group on remote hosts do not match the owner and group assigned to source files.
+Preserving the owner and group during transfer can result in errors with permissions or leaking sensitive information.
+
+When you synchronize files, you should avoid transferring the owner and group by setting `owner: false` and `group: false` arguments.
+When you unpack archives with the `ansible.builtin.unarchive` module you should set the `--no-same-owner` option.
+
+This is an opt-in rule.
+You must enable it in your Ansible-lint configuration as follows:
+
+```yaml
+enable_list:
+  - no-same-owner
+```
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Synchronize conf file
+      ansible.posix.synchronize:
+        src: /path/conf.yaml
+        dest: /path/conf.yaml # <- Transfers the owner and group for the file.
+    - name: Extract tarball to path
+      ansible.builtin.unarchive:
+        src: "{{ file }}.tar.gz"
+        dest: /my/path/ # <- Transfers the owner and group for the file.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Synchronize conf file
+      ansible.posix.synchronize:
+        src: /path/conf.yaml
+        dest: /path/conf.yaml
+        owner: false
+        group: false # <- Does not transfer the owner and group for the file.
+    - name: Extract tarball to path
+      ansible.builtin.unarchive:
+        src: "{{ file }}.tar.gz"
+        dest: /my/path/
+        extra_opts:
+          - --no-same-owner # <- Does not transfer the owner and group for the file.
+```

```

Locations:

- `docs/rules/no-same-owner.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/no-tabs.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/no-tabs.md b/docs/rules/no-tabs.md
deleted file mode 120000
index d938e62..0000000
--- a/docs/rules/no-tabs.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/no_tabs.md
\ No newline at end of file
diff --git a/docs/rules/no-tabs.md b/docs/rules/no-tabs.md
new file mode 100644
index 0000000..7895122
--- /dev/null
+++ b/docs/rules/no-tabs.md
@@ -0,0 +1,38 @@
+# no-tabs
+
+This rule checks for the tab character. The `\t` tab character can result in
+unexpected display or formatting issues. You should always use spaces instead of
+tabs.
+
+!!! note
+
+    This rule does not trigger alerts for tab characters in the ``ansible.builtin.lineinfile`` module.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Do not trigger the rule
+      ansible.builtin.lineinfile:
+        path: some.txt
+        regexp: '^\t$'
+        line: 'string with \t inside'
+    - name: Trigger the rule with a debug message
+      ansible.builtin.debug:
+        msg: "Using the \t character can cause formatting issues." # <- Includes the tab character.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Do not trigger the no-tabs rule
+      ansible.builtin.debug:
+        msg: "Using space characters avoids formatting issues."
+```

```

Locations:

- `docs/rules/no-tabs.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/only-builtins.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/only-builtins.md b/docs/rules/only-builtins.md
deleted file mode 120000
index 7fa5e7a..0000000
--- a/docs/rules/only-builtins.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/only_builtins.md
\ No newline at end of file
diff --git a/docs/rules/only-builtins.md b/docs/rules/only-builtins.md
new file mode 100644
index 0000000..750e194
--- /dev/null
+++ b/docs/rules/only-builtins.md
@@ -0,0 +1,36 @@
+# only-builtins
+
+This rule checks that playbooks use actions from the `ansible.builtin` collection only.
+
+This is an opt-in rule.
+You must enable it in your Ansible-lint configuration as follows:
+
+```yaml
+enable_list:
+  - only-builtins
+```
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: all
+  tasks:
+    - name: Deploy a Helm chart for Prometheus
+      kubernetes.core.helm: # <- Uses a non-builtin collection.
+        name: test
+        chart_ref: stable/prometheus
+        release_namespace: monitoring
+        create_namespace: true
+```
+
+## Correct Code
+
+```yaml
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Run a shell command
+      ansible.builtin.shell: echo This playbook uses actions from the builtin collection only.
+```

```

Locations:

- `docs/rules/only-builtins.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/package-latest.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/package-latest.md b/docs/rules/package-latest.md
deleted file mode 120000
index 18d6723..0000000
--- a/docs/rules/package-latest.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/package_latest.md
\ No newline at end of file
diff --git a/docs/rules/package-latest.md b/docs/rules/package-latest.md
new file mode 100644
index 0000000..d83e973
--- /dev/null
+++ b/docs/rules/package-latest.md
@@ -0,0 +1,83 @@
+# package-latest
+
+This rule checks that package managers install software in a controlled, safe manner.
+
+Package manager modules, such as `ansible.builtin.dnf`, include a `state` parameter that configures how Ansible installs software.
+In production environments, you should set `state` to `present` and specify a target version to ensure that packages are installed to a planned and tested version.
+
+Setting `state` to `latest` not only installs software, it performs an update and installs additional packages.
+This can result in performance degradation or loss of service.
+If you do want to update packages to the latest version, you should also set the `update_only` or `only_upgrade` parameter to `true` based on package manager to avoid installing additional packages.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Install Ansible
+      ansible.builtin.dnf:
+        name: ansible
+        state: latest # <- Installs the latest package.
+
+    - name: Install Ansible-lint
+      ansible.builtin.pip:
+        name: ansible-lint
+      args:
+        state: latest # <- Installs the latest package.
+
+    - name: Install some-package
+      ansible.builtin.package:
+        name: some-package
+        state: latest # <- Installs the latest package.
+
+    - name: Install sudo with update_only to false
+      ansible.builtin.dnf:
+        name: sudo
+        state: latest
+        update_only: false # <- Updates and installs packages.
+
+    - name: Install sudo with only_upgrade to false
+      ansible.builtin.apt:
+        name: sudo
+        state: latest
+        only_upgrade: false # <- Upgrades and installs packages
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Install Ansible
+      ansible.builtin.dnf:
+        name: ansible-2.12.7.0
+        state: present # <- Pins the version to install with dnf.
+
+    - name: Install Ansible-lint
+      ansible.builtin.pip:
+        name: ansible-lint
+      args:
+        state: present
+        version: 5.4.0 # <- Pins the version to install with pip.
+
+    - name: Install some-package
+      ansible.builtin.package:
+        name: some-package
+        state: present # <- Ensures the package is installed.
+
+    - name: Update sudo with update_only to true
+      ansible.builtin.dnf:
+        name: sudo
+        state: latest
+        update_only: true # <- Updates but does not install additional packages.
+
+    - name: Install sudo with only_upgrade to true
+      ansible.builtin.apt:
+        name: sudo
+        state: latest
+        only_upgrade: true # <- Upgrades but does not install additional packages.
+```

```

Locations:

- `docs/rules/package-latest.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/parser-error.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/parser-error.md b/docs/rules/parser-error.md
deleted file mode 120000
index 954422f..0000000
--- a/docs/rules/parser-error.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/_internal/parser-error.md
\ No newline at end of file
diff --git a/docs/rules/parser-error.md b/docs/rules/parser-error.md
new file mode 100644
index 0000000..f6c7649
--- /dev/null
+++ b/docs/rules/parser-error.md
@@ -0,0 +1,5 @@
+# parser-error
+
+**AnsibleParserError.**
+
+Ansible parser fails; this usually indicates an invalid file.

```

Locations:

- `docs/rules/parser-error.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/partial-become.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/partial-become.md b/docs/rules/partial-become.md
deleted file mode 120000
index f57aa23..0000000
--- a/docs/rules/partial-become.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/partial_become.md
\ No newline at end of file
diff --git a/docs/rules/partial-become.md b/docs/rules/partial-become.md
new file mode 100644
index 0000000..0f1f633
--- /dev/null
+++ b/docs/rules/partial-become.md
@@ -0,0 +1,126 @@
+# partial-become
+
+This rule checks that privilege escalation is activated when changing users.
+
+To perform an action as a different user with the `become_user` directive, you
+must set `become: true`.
+
+This rule can produce the following messages:
+
+- `partial-become[play]`: become_user requires become to work as expected, at
+  play level.
+- `partial-become[task]`: become_user requires become to work as expected, at
+  task level.
+
+!!! warning
+
+    While Ansible inherits `become` and `become_user` from upper levels,
+    like play level or command line, we do not look at these values. This rule
+    requires you to be explicit and always define both in the same place, mainly
+    in order to prevent accidents when some tasks are moved from one location to
+    another one.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  become: true # <- Activates privilege escalation.
+  tasks:
+    - name: Start the httpd service as the apache user
+      ansible.builtin.service:
+        name: httpd
+        state: started
+      become_user: apache # <- "become: true" should be set here, not at play level.
+```
+
+## Correct Code
+
+```yaml
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Start the httpd service as the apache user
+      ansible.builtin.service:
+        name: httpd
+        state: started
+      become: true # <- Activates privilege escalation.
+      become_user: apache # <- Changes the user with the desired privileges.
+
+# Stand alone playbook alternative, applies to all tasks
+
+- name: Example playbook
+  hosts: localhost
+  become: true # <- Activates privilege escalation.
+  become_user: apache # <- Changes the user with the desired privileges.
+  tasks:
+    - name: Start the httpd service as the apache user
+      ansible.builtin.service:
+        name: httpd
+        state: started
+```
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook 1
+  hosts: localhost
+  become: true # <- Activates privilege escalation.
+  tasks:
+    - name: Include a task file
+      ansible.builtin.include_tasks: tasks.yml
+```
+
+```yaml
+---
+- name: Example playbook 2
+  hosts: localhost
+  tasks:
+    - name: Include a task file
+      ansible.builtin.include_tasks: tasks.yml
+```
+
+```yaml
+# tasks.yml
+- name: Start the httpd service as the apache user
+  ansible.builtin.service:
+    name: httpd
+    state: started
+  become_user: apache # <- "become: true" should be set here, not rely on play level.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook 1
+  hosts: localhost
+  tasks:
+    - name: Include a task file
+      ansible.builtin.include_tasks: tasks.yml
+```
+
+```yaml
+---
+- name: Example playbook 2
+  hosts: localhost
+  tasks:
+    - name: Include a task file
+      ansible.builtin.include_tasks: tasks.yml
+```
+
+```yaml
+# tasks.yml
+- name: Start the httpd service as the apache user
+  ansible.builtin.service:
+    name: httpd
+    state: started
+  become: true # <- Activates privilege escalation.
+  become_user: apache # <- Changes the user with the desired privileges.
+```
+
+!!! note
+
+    This rule can be automatically fixed using [`--fix`](../autofix.md) option.

```

Locations:

- `docs/rules/partial-become.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/playbook-extension.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/playbook-extension.md b/docs/rules/playbook-extension.md
deleted file mode 120000
index 429aa2f..0000000
--- a/docs/rules/playbook-extension.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/playbook_extension.md
\ No newline at end of file
diff --git a/docs/rules/playbook-extension.md b/docs/rules/playbook-extension.md
new file mode 100644
index 0000000..a5b0e0d
--- /dev/null
+++ b/docs/rules/playbook-extension.md
@@ -0,0 +1,14 @@
+# playbook-extension
+
+This rule checks the file extension for playbooks is either `.yml` or `.yaml`.
+Ansible playbooks are expressed in YAML format with minimal syntax.
+
+The [YAML syntax](https://docs.ansible.com/projects/ansible/latest/reference_appendices/YAMLSyntax.html#yaml-syntax) reference provides additional detail.
+
+## Problematic Code
+
+This rule is triggered if Ansible playbooks do not have a file extension or use an unsupported file extension such as `playbook.json` or `playbook.xml`.
+
+## Correct Code
+
+Save Ansible playbooks as valid YAML with the `.yml` or `.yaml` file extension.

```

Locations:

- `docs/rules/playbook-extension.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/risky-file-permissions.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/risky-file-permissions.md b/docs/rules/risky-file-permissions.md
deleted file mode 120000
index a6718bf..0000000
--- a/docs/rules/risky-file-permissions.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/risky_file_permissions.md
\ No newline at end of file
diff --git a/docs/rules/risky-file-permissions.md b/docs/rules/risky-file-permissions.md
new file mode 100644
index 0000000..a87b933
--- /dev/null
+++ b/docs/rules/risky-file-permissions.md
@@ -0,0 +1,60 @@
+# risky-file-permissions
+
+This rule is triggered by various modules that could end up creating new files
+on disk with permissions that might be too open, or unpredictable. Please read
+the documentation of each module carefully to understand the implications of
+using different argument values, as these make the difference between using the
+module safely or not. The fix depends on each module and also your particular
+situation.
+
+Some modules have a `create` argument that defaults to `true`. For those you
+either need to set `create: false` or provide some permissions like `mode: 0600`
+to make the behavior predictable and not dependent on the current system
+settings.
+
+Modules that are checked:
+
+- [`ansible.builtin.assemble`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/assemble_module.html)
+- [`ansible.builtin.copy`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/copy_module.html)
+- [`ansible.builtin.file`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/file_module.html)
+- [`ansible.builtin.get_url`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/get_url_module.html)
+- [`ansible.builtin.replace`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/replace_module.html)
+- [`ansible.builtin.template`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/template_module.html)
+- [`community.general.archive`](https://docs.ansible.com/projects/ansible/latest/collections/community/general/archive_module.html)
+- [`community.general.ini_file`](https://docs.ansible.com/projects/ansible/latest/collections/community/general/ini_file_module.html)
+
+!!! warning
+
+    This rule does not take [module_defaults](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_module_defaults.html) configuration into account.
+    There are currently no plans to implement this feature because changing task location can also change task behavior.
+
+## Problematic code
+
+```yaml
+---
+- name: Unsafe example of using ini_file
+  community.general.ini_file:
+    path: foo
+    create: true
+```
+
+## Correct code
+
+```yaml
+---
+- name: Safe example of using ini_file (1st solution)
+  community.general.ini_file:
+    path: foo
+    create: false  # prevents creating a file with potentially insecure permissions
+
+- name: Safe example of using ini_file (2nd solution)
+  community.general.ini_file:
+    path: foo
+    mode: "0600"  # explicitly sets the desired permissions, to make the results predictable
+
+- name: Safe example of using copy (3rd solution)
+  ansible.builtin.copy:
+    src: foo
+    dest: bar
+    mode: preserve   # copy has a special mode that sets the same permissions as the source file
+```

```

Locations:

- `docs/rules/risky-file-permissions.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/risky-octal.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/risky-octal.md b/docs/rules/risky-octal.md
deleted file mode 120000
index dffaad5..0000000
--- a/docs/rules/risky-octal.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/risky_octal.md
\ No newline at end of file
diff --git a/docs/rules/risky-octal.md b/docs/rules/risky-octal.md
new file mode 100644
index 0000000..c3c4cc0
--- /dev/null
+++ b/docs/rules/risky-octal.md
@@ -0,0 +1,49 @@
+# risky-octal
+
+This rule checks that octal file permissions are strings that contain a leading
+zero or are written in
+[symbolic modes](https://www.gnu.org/software/findutils/manual/html_node/find_html/Symbolic-Modes.html),
+such as `u+rwx` or `u=rw,g=r,o=r`.
+
+Using integers or octal values in YAML can result in unexpected behavior. For
+example, the YAML loader interprets `0644` as the decimal number `420` but
+putting `644` there will produce very different results.
+
+Modules that are checked:
+
+- [`ansible.builtin.assemble`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/assemble_module.html)
+- [`ansible.builtin.copy`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/copy_module.html)
+- [`ansible.builtin.file`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/file_module.html)
+- [`ansible.builtin.replace`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/replace_module.html)
+- [`ansible.builtin.template`](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/template_module.html)
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Unsafe example of declaring Numeric file permissions
+      ansible.builtin.file:
+        path: /etc/foo.conf
+        owner: foo
+        group: foo
+        mode: 644
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Safe example of declaring Numeric file permissions (1st solution)
+      ansible.builtin.file:
+        path: /etc/foo.conf
+        owner: foo
+        group: foo
+        mode: "0644" # <- quoting and the leading zero will prevent surprises
+        # "0o644" is also a valid alternative.
+```

```

Locations:

- `docs/rules/risky-octal.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/risky-shell-pipe.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/risky-shell-pipe.md b/docs/rules/risky-shell-pipe.md
deleted file mode 120000
index 444efa2..0000000
--- a/docs/rules/risky-shell-pipe.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/risky_shell_pipe.md
\ No newline at end of file
diff --git a/docs/rules/risky-shell-pipe.md b/docs/rules/risky-shell-pipe.md
new file mode 100644
index 0000000..dfede8e
--- /dev/null
+++ b/docs/rules/risky-shell-pipe.md
@@ -0,0 +1,43 @@
+# risky-shell-pipe
+
+This rule checks for the bash `pipefail` option with the Ansible `shell` module.
+
+You should always set `pipefail` when piping output from one command to another.
+The return status of a pipeline is the exit status of the command. The
+`pipefail` option ensures that tasks fail as expected if the first command
+fails.
+
+As this requirement does not apply to PowerShell, for shell commands that have
+`pwsh` inside `executable` attribute, this rule will not trigger.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  tasks:
+    - name: Pipeline without pipefail
+      ansible.builtin.shell: false | cat
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  become: false
+  tasks:
+    - name: Pipeline with pipefail
+      ansible.builtin.shell:
+        cmd: set -o pipefail && false | cat
+        executable: /bin/bash
+
+    - name: Pipeline with pipefail, multi-line
+      ansible.builtin.shell:
+        cmd: |
+          set -o pipefail # <-- adding this will prevent surprises
+          false | cat
+        executable: /bin/bash
+```

```

Locations:

- `docs/rules/risky-shell-pipe.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/role-name.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/role-name.md b/docs/rules/role-name.md
deleted file mode 120000
index e050ccd..0000000
--- a/docs/rules/role-name.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/role_name.md
\ No newline at end of file
diff --git a/docs/rules/role-name.md b/docs/rules/role-name.md
new file mode 100644
index 0000000..2287dc1
--- /dev/null
+++ b/docs/rules/role-name.md
@@ -0,0 +1,36 @@
+# role-name
+
+This rule checks role names to ensure they conform with requirements.
+
+Role names must contain only lowercase alphanumeric characters and the underscore `_` character.
+Role names must also start with an alphabetic character.
+
+For more information see the [roles directory](https://docs.ansible.com/projects/ansible/devel/dev_guide/developing_collections_structure.html#roles-directory) topic in Ansible documentation.
+
+`role-name[path]` message tells you to avoid using paths when importing roles.
+You should only rely on Ansible's ability to find the role and refer to them
+using fully qualified names.
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  roles:
+    - 1myrole # <- Does not start with an alphabetic character.
+    - myrole2[*^ # <- Contains invalid special characters.
+    - myRole_3 # <- Contains uppercase alphabetic characters.
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  roles:
+    - myrole1 # <- Starts with an alphabetic character.
+    - myrole2 # <- Contains only alphanumeric characters.
+    - myrole_3 # <- Contains only lowercase alphabetic characters.
+```

```

Locations:

- `docs/rules/role-name.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/run-once.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/run-once.md b/docs/rules/run-once.md
deleted file mode 120000
index b238e25..0000000
--- a/docs/rules/run-once.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/run_once.md
\ No newline at end of file
diff --git a/docs/rules/run-once.md b/docs/rules/run-once.md
new file mode 100644
index 0000000..c24bbd7
--- /dev/null
+++ b/docs/rules/run-once.md
@@ -0,0 +1,65 @@
+# run-once
+
+This rule warns against the use of `run_once` when the `strategy` is set to
+`free`.
+
+This rule can produce the following messages:
+
+- `run-once[play]`: Play uses `strategy: free`.
+- `run-once[task]`: Using `run_once` may behave differently if the `strategy` is
+  set to `free`.
+
+For more information see the following topics in Ansible documentation:
+
+- [free strategy](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/free_strategy.html#free-strategy)
+- [selecting a strategy](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_strategies.html#selecting-a-strategy)
+- [run_once(playbook keyword) more info](https://docs.ansible.com/projects/ansible/latest/reference_appendices/playbooks_keywords.html)
+
+!!! warning
+
+    The reason for the existence of this rule is for reminding users that `run_once`
+    is not providing any warranty that the task will run only once.
+    This rule will always trigger regardless of the value configured inside the 'strategy' field. That is because the effective value used at runtime can be different than the value inside the file. For example, ansible command line arguments can alter it.
+
+It is perfectly fine to add `# noqa: run-once[task]` to mark the warning as
+acknowledged and ignored.
+
+## Problematic Code
+
+```yaml
+---
+- name: "Example with run_once"
+  hosts: all
+  strategy: free # <-- avoid use of strategy as free
+  gather_facts: false
+  tasks:
+    - name: Task with run_once
+      ansible.builtin.debug:
+        msg: "Test"
+      run_once: true # <-- avoid use of strategy as free at play level when using run_once at task level
+```
+
+## Correct Code
+
+```yaml
+- name: "Example without run_once"
+  hosts: all
+  gather_facts: false
+  tasks:
+    - name: Task without run_once
+      ansible.builtin.debug:
+        msg: "Test"
+```
+
+```yaml
+- name: "Example of using run_once with strategy other than free"
+  hosts: all
+  strategy: linear
+  # strategy: free # noqa: run-once[play] (if using strategy: free can skip it this way)
+  gather_facts: false
+  tasks: # <-- use noqa to disable rule violations for specific tasks
+    - name: Task with run_once # noqa: run-once[task]
+      ansible.builtin.debug:
+        msg: "Test"
+      run_once: true
+```

```

Locations:

- `docs/rules/run-once.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/sanity.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/sanity.md b/docs/rules/sanity.md
deleted file mode 120000
index 71346b4..0000000
--- a/docs/rules/sanity.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/sanity.md
\ No newline at end of file
diff --git a/docs/rules/sanity.md b/docs/rules/sanity.md
new file mode 100644
index 0000000..f17cdaf
--- /dev/null
+++ b/docs/rules/sanity.md
@@ -0,0 +1,53 @@
+# sanity
+
+This rule checks the `tests/sanity/ignore-x.x.txt` file for disallowed ignores.
+This rule is extremely opinionated and enforced by Partner Engineering as a requirement for Red Hat Certification. The
+currently allowed ruleset is subject to change, but is starting at a minimal
+number of allowed ignores for maximum test enforcement. Any commented-out ignore
+entries are not evaluated, and ignore files for unsupported versions of ansible-core are not evaluated.
+
+This rule can produce messages like:
+
+- `sanity[cannot-ignore]` - Ignore file contains {test} at line {line_num},
+  which is not a permitted ignore.
+- `sanity[bad-ignore]` - Ignore file entry at {line_num} is formatted
+  incorrectly. Please review.
+
+Currently allowed ignores for all Ansible versions are:
+
+- `validate-modules:missing-gplv3-license`
+- `action-plugin-docs`
+- `import-2.6`
+- `import-2.6!skip`
+- `import-2.7`
+- `import-2.7!skip`
+- `import-3.5`
+- `import-3.5!skip`
+- `compile-2.6`
+- `compile-2.6!skip`
+- `compile-2.7`
+- `compile-2.7!skip`
+- `compile-3.5`
+- `compile-3.5!skip`
+- `shellcheck`
+- `shebang`
+- `pylint:used-before-assignment`
+
+## Problematic code
+
+```
+# tests/sanity/ignore-x.x.txt
+plugins/module_utils/ansible_example_module.py import-3.6!skip
+```
+
+```
+# tests/sanity/ignore-x.x.txt
+plugins/module_utils/ansible_example_module.oops-3.6!skip
+```
+
+## Correct code
+
+```
+# tests/sanity/ignore-x.x.txt
+plugins/module_utils/ansible_example_module.py import-2.7!skip
+```

```

Locations:

- `docs/rules/sanity.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/schema.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/schema.md b/docs/rules/schema.md
deleted file mode 120000
index a278289..0000000
--- a/docs/rules/schema.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/schema.md
\ No newline at end of file
diff --git a/docs/rules/schema.md b/docs/rules/schema.md
new file mode 100644
index 0000000..cde0628
--- /dev/null
+++ b/docs/rules/schema.md
@@ -0,0 +1,81 @@
+# schema
+
+The `schema` rule validates Ansible metadata files against JSON schemas. These
+schemas ensure the compatibility of Ansible syntax content across versions.
+
+This `schema` rule is **mandatory**. You cannot use inline `noqa` comments to
+ignore it.
+
+Ansible-lint validates the `schema` rule before processing other rules. This
+prevents unexpected syntax from triggering multiple rule violations.
+
+## Validated schema
+
+Ansible-lint currently validates several schemas that are maintained in separate
+projects and updated independently to ansible-lint.
+
+> Report bugs related to schema in their respective repository and not in the
+> ansible-lint project.
+
+Maintained in the [ansible-lint](https://github.com/ansible/ansible-lint)
+project:
+
+- `schema[ansible-lint-config]` validates
+  [ansible-lint configuration](https://github.com/ansible/ansible-lint/blob/main/src/ansiblelint/schemas/ansible-lint-config.json)
+- `schema[role-arg-spec]` validates
+  [role argument specs](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html#specification-format)
+  which is a little bit different than the module argument spec.
+- `schema[execution-environment]` validates
+  [execution environments](https://legacy-controller-docs.ansible.com/automation-controller/)
+- `schema[galaxy]` validates
+  [collection metadata](https://docs.ansible.com/projects/ansible/latest/dev_guide/collections_galaxy_meta.html).
+- `schema[inventory]` validates
+  [inventory files](https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html)
+  that match `inventory/*.yml`.
+- `schema[meta-runtime]` validates
+  [runtime information](https://docs.ansible.com/projects/ansible/devel/dev_guide/developing_collections_structure.html#meta-directory-and-runtime-yml)
+  that matches `meta/runtime.yml`
+- `schema[meta]` validates metadata for roles that match `meta/main.yml`. See
+  [role-dependencies](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_reuse_roles.html#role-dependencies)
+  or
+  [role/metadata.py](https://github.com/ansible/ansible/blob/devel/lib/ansible/playbook/role/metadata.py#L79))
+  for details.
+- `schema[play-argspec]` validates Ansible playbook [argspec files](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/validate_argument_spec_module.html).
+- `schema[playbook]` validates Ansible playbooks.
+- `schema[requirements]` validates Ansible
+  [requirements](https://docs.ansible.com/projects/ansible/latest/galaxy/user_guide.html#install-multiple-collections-with-a-requirements-file)
+  files that match `requirements.yml`.
+- `schema[tasks]` validates Ansible task files that match `tasks/**/*.yml`.
+- `schema[vars]` validates Ansible
+  [variables](https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html)
+  that match `vars/*.yml` and `defaults/*.yml`.
+
+Maintained in the
+[ansible-navigator](https://github.com/ansible/ansible-navigator) project:
+
+- `schema[ansible-navigator]` validates
+  [ansible-navigator configuration](https://github.com/ansible/ansible-navigator/blob/main/src/ansible_navigator/data/ansible-navigator.json)
+
+## schema[meta]
+
+For `meta/main.yml` files, Ansible-lint requires a `galaxy_info.standalone`
+property that clarifies if a role is an old standalone one or a new one,
+collection based:
+
+```yaml
+galaxy_info:
+  standalone: true # <-- this is a standalone role (not part of a collection)
+```
+
+Ansible-lint requires the `standalone` key to avoid confusion and provide more
+specific error messages. For example, the `meta` schema will require some
+properties only for standal
... (truncated)
```

Locations:

- `docs/rules/schema.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/syntax-check.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/syntax-check.md b/docs/rules/syntax-check.md
deleted file mode 120000
index 0e5e8f1..0000000
--- a/docs/rules/syntax-check.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/syntax_check.md
\ No newline at end of file
diff --git a/docs/rules/syntax-check.md b/docs/rules/syntax-check.md
new file mode 100644
index 0000000..9d84aee
--- /dev/null
+++ b/docs/rules/syntax-check.md
@@ -0,0 +1,68 @@
+# syntax-check
+
+Our linter runs `ansible-playbook --syntax-check` on all playbooks, and if any
+of these reports a syntax error, this stops any further processing of these
+files.
+
+This error **cannot be disabled** due to being a prerequisite for other steps.
+You can exclude these files from linting, but it is better to make sure they can
+be loaded by Ansible. This is often achieved by editing the inventory file
+and/or `ansible.cfg` so ansible can load required variables.
+
+If undefined variables cause the failure, you can use the Jinja `default()`
+filter to provide fallback values, like in the example below.
+
+This rule is among the few `unskippable` rules that cannot be added to
+`skip_list` or `warn_list`. One possible workaround is to add the entire file to
+the `exclude_paths`. This is a valid approach for special cases, like testing
+fixtures that are invalid on purpose.
+
+One of the most common sources of errors is a failure to assert the presence of
+various variables at the beginning of the playbook.
+
+This rule can produce messages like:
+
+- `syntax-check[empty-playbook]`: Empty playbook, nothing to do
+- `syntax-check[malformed]`: A malformed block was encountered while loading a block
+- `syntax-check[missing-file]`: Unable to retrieve file contents ... Could not find or access ...
+- `syntax-check[unknown-module]`: couldn't resolve module/action
+- `syntax-check[specific]`: for other errors not mentioned above.
+
+## syntax-check[unknown-module]
+
+The linter relies on ansible-core code to load the ansible code and it will
+produce a syntax error if the code refers to ansible content that is not
+installed. You must ensure that all collections and roles used inside your
+repository are listed inside a [`requirements.yml`](https://docs.ansible.com/projects/ansible/latest/galaxy/user_guide.html#installing-roles-and-collections-from-the-same-requirements-yml-file) file, so the linter can
+install them when they are missing.
+
+Valid location for `requirements.yml` are:
+
+- `requirements.yml`
+- `roles/requirements.yml`
+- `collections/requirements.yml`
+- `tests/requirements.yml`
+- `tests/integration/requirements.yml`
+- `tests/unit/requirements.yml`
+
+Note: If requirements are test related then they should be inside `tests/`.
+
+## Problematic code
+
+```yaml
+---
+- name:
+    Bad use of variable inside hosts block (wrong assumption of it being
+    defined)
+  hosts: "{{ my_hosts }}"
+  tasks: []
+```
+
+## Correct code
+
+```yaml
+---
+- name: Good use of variable inside hosts, without assumptions
+  hosts: "{{ my_hosts | default([]) }}"
+  tasks: []
+```

```

Locations:

- `docs/rules/syntax-check.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/var-naming.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/var-naming.md b/docs/rules/var-naming.md
deleted file mode 120000
index 50bc37b..0000000
--- a/docs/rules/var-naming.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/var_naming.md
\ No newline at end of file
diff --git a/docs/rules/var-naming.md b/docs/rules/var-naming.md
new file mode 100644
index 0000000..0d7148d
--- /dev/null
+++ b/docs/rules/var-naming.md
@@ -0,0 +1,80 @@
+# var-naming
+
+This rule checks variable names to ensure they conform with requirements.
+
+Variable names must contain only lowercase alphanumeric characters and the
+underscore `_` character. Variable names must also start with either an
+alphabetic or underscore `_` character.
+
+For more information see the [creating valid variable names][var-names] topic in
+Ansible documentation and [Naming things (Good Practices for Ansible)][cop].
+
+You should also be fully aware of [special variables][magic-vars], also known as
+magic variables, especially as most of them can only be read. While Ansible will
+just ignore any attempt to set them, the linter will notify the user, so they
+would not be confused about a line that does not effectively do anything.
+
+Possible errors messages:
+
+- `var-naming[non-string]`: Variables names must be strings.
+- `var-naming[non-ascii]`: Variables names must be ASCII.
+- `var-naming[no-keyword]`: Variables names must not be Python keywords.
+- `var-naming[no-jinja]`: Variables names must not contain jinja2 templating.
+- `var-naming[pattern]`: Variables names should match ... regex.
+- `var-naming[no-role-prefix]`: Variables names from within roles should use
+  `role_name_` as a prefix. Underlines are accepted before the prefix.
+- `var-naming[no-reserved]`: Variables names must not be Ansible reserved names.
+- `var-naming[read-only]`: This special variable is read-only.
+
+!!! note
+
+    When using `include_role` or `import_role` with `vars`, vars should start
+    with included role name prefix. As this role might not be compliant
+    with this rule yet, you might need to temporarily disable this rule using
+    a `# noqa: var-naming[no-role-prefix]` comment.
+
+    In all other task types variable names defined in `vars` are considered
+    task-scoped and do not require the role prefix.
+
+## Settings
+
+This rule behavior can be changed by altering the below settings:
+
+```yaml
+# .ansible-lint
+var_naming_pattern: "^[a-z_][a-z0-9_]*$"
+```
+
+## Problematic Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  vars:
+    CamelCase: true # <- Contains a mix of lowercase and uppercase characters.
+    ALL_CAPS: bar # <- Contains only uppercase characters.
+    v@r!able: baz # <- Contains special characters.
+    hosts: [] # <- hosts is an Ansible reserved name
+    role_name: boo # <-- invalid as being Ansible special magic variable
+```
+
+## Correct Code
+
+```yaml
+---
+- name: Example playbook
+  hosts: localhost
+  vars:
+    lowercase: true # <- Contains only lowercase characters.
+    no_caps: bar # <- Does not contains uppercase characters.
+    variable: baz # <- Does not contain special characters.
+    my_hosts: [] # <- Does not use a reserved names.
+    my_role_name: boo
+```
+
+[cop]: https://redhat-cop.github.io/automation-good-practices/#_naming_things
+[var-names]:
+  https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html#creating-valid-variable-names
+[magic-vars]:
+  https://docs.ansible.com/projects/ansible/latest/reference_appendices/special_variables.html

```

Locations:

- `docs/rules/var-naming.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/warning.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/warning.md b/docs/rules/warning.md
deleted file mode 120000
index 9944a53..0000000
--- a/docs/rules/warning.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/_internal/warning.md
\ No newline at end of file
diff --git a/docs/rules/warning.md b/docs/rules/warning.md
new file mode 100644
index 0000000..01f7d4e
--- /dev/null
+++ b/docs/rules/warning.md
@@ -0,0 +1,9 @@
+# warning
+
+`warning` is a special type of internal rule that is used to report generic
+runtime warnings found during execution. As stated by its name, they are not
+counted as errors, so they do not influence the final outcome.
+
+- `warning[raw-non-string]` indicates that you are using
+  `[raw](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/raw_module.html#ansible-collections-ansible-builtin-raw-module)`
+  module with non-string arguments, which is not supported by Ansible.

```

Locations:

- `docs/rules/warning.md`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed docs/rules/yaml.md without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/docs/rules/yaml.md b/docs/rules/yaml.md
deleted file mode 120000
index b033a46..0000000
--- a/docs/rules/yaml.md
+++ /dev/null
@@ -1 +0,0 @@
-../../src/ansiblelint/rules/yaml.md
\ No newline at end of file
diff --git a/docs/rules/yaml.md b/docs/rules/yaml.md
new file mode 100644
index 0000000..ce8420b
--- /dev/null
+++ b/docs/rules/yaml.md
@@ -0,0 +1,159 @@
+# yaml
+
+This rule checks YAML syntax by using [yamllint] library but with a
+[specific default configuration](#yamllint-configuration), one that is
+compatible with both, our internal reformatter (`--fix`) and also [prettier].
+
+You can disable YAML syntax violations by adding `yaml` to the `skip_list` in
+your Ansible-lint configuration as follows:
+
+```yaml
+skip_list:
+  - yaml
+```
+
+For more fine-grained control, disable violations for specific rules using tag
+identifiers in the `yaml[yamllint_rule]` format as follows:
+
+```yaml
+skip_list:
+  - yaml[trailing-spaces]
+  - yaml[indentation]
+```
+
+These settings control whether YAML violations are reported. They do not disable
+YAML reformatting performed by [`--fix`](../autofix.md). When `--fix` is used,
+Ansible-lint can still update YAML formatting for files that contain skipped
+`yaml[...]` violations. Run without `--fix` if you need to leave those formatting
+details untouched.
+
+If you want Ansible-lint to report YAML syntax violations as warnings, and not
+fatal errors, add tag identifiers to the `warn_list` in your configuration, for
+example:
+
+```yaml
+warn_list:
+  - yaml[document-start]
+```
+
+!!! warning
+
+    You cannot use `tags: [skip_ansible_lint]` to disable this rule but you can
+    use [yamllint magic comments](https://yamllint.readthedocs.io/en/stable/disable_with_comments.html#disabling-checks-for-all-or-part-of-the-file) for tuning it.
+
+See the
+[list of yamllint rules](https://yamllint.readthedocs.io/en/stable/rules.html)
+for more information.
+
+Some of the detailed error codes that you might see are:
+
+- `yaml[brackets]` - _too few spaces inside empty brackets_, or _too many spaces
+  inside brackets_
+- `yaml[colons]` - _too many spaces before colon_, or _too many spaces after
+  colon_
+- `yaml[commas]` - _too many spaces before comma_, or _too few spaces after
+  comma_
+- `yaml[comments-indentation]` - _Comment not indented like content_
+- `yaml[comments]` - _Too few spaces before comment_, or _Missing starting space
+  in comment_
+- `yaml[document-start]` - _missing document start "---"_ or _found forbidden
+  document start "---"_
+- `yaml[empty-lines]` - _too many blank lines (...> ...)_
+- `yaml[indentation]` - _Wrong indentation: expected ... but found ..._
+- `yaml[key-duplicates]` - _Duplication of key "..." in mapping_
+- `yaml[line-length]` - _Line too long (... > ... characters)_
+- `yaml[new-line-at-end-of-file]` - _No new line character at the end of file_
+- `yaml[octal-values]`: forbidden implicit or explicit [octal](#octals) value
+- `yaml[syntax]` - YAML syntax is broken
+- `yaml[trailing-spaces]` - Spaces are found at the end of lines
+- `yaml[truthy]` - _Truthy value should be one of ..._
+
+## Octals
+
+As [YAML specification] regarding octal values changed at least 3 times in
+[1.1], [1.2.0] and [1.2.2] we now require users to always add quotes around
+octal values, so the YAML loaders will all load them as strings, providing a
+consistent behavior. This is also safer as JSON does not support octal values
+either.
+
+By default, yamllint does not check for octals but our custom default ruleset
+for it does check these. If for some reason, you do not want to follow our
+defaults, you can create a `.yamllint` file in your project and this will take
+precedence over our defaults.
+
+## Problematic code
+
+```yaml
+# Missing YAML document start.
+foo: 0777 # <-- yaml[octal-values]
+foo2: 0o777 # <-- yaml[octal-values]
+foo2: ... # <-- yaml[key-duplicates]
+bar: ...       # <-- yaml[comments-indentation]
+```
+
+## Correct code
+
+```yaml
+---
+foo: "0777" # <-- Explicitly quoting octal is less risky.
+foo2: "0o777" # <-- Explicitly quot
... (truncated)
```

Locations:

- `docs/rules/yaml.md`

## Iteration Notes

### Iteration 1

**Fixes applied:** github-env-injection, script-injection, static-inline-injection, prior-fix

**Notes:**

action.yml changes:
- All ${{ }} expressions are out of the run: blocks and passed in through env:.
- working_directory, action_ref and reqs_file have newlines stripped before they are written to GITHUB_OUTPUT / GITHUB_ENV.
- The wget path and URL are now double-quoted.
- python_version, requirements_file and expected_return_code are quoted variables.
- args used to be pasted straight into the script as an expression, so the shell honored quotes inside it. To keep that behavior it is now split with the quote-aware xargs method into a bash array, with a guard for an empty value and a check that fails on an unmatched quote. I did not use the plain array assignment the finding suggested, because that would drop the quote handling.
- The fallback ref for the ansible-lint fetch is now the upstream tag v26.11.0, because github.action_ref would name a mirror commit. Two comments that contained github.action_ref expressions were removed, as the previous harden did.

I did not re-apply the docs/rules/*.md part of the previous harden. That patch only turned symlinks into regular file copies; it isn't a security fix, and these docs are not part of what the action runs.


Welcome to the Contract wiki!

Validating OpenShift YAML files locally involves checking the syntax and structure of the YAML files as well as ensuring they conform to the OpenShift and Kubernetes API specifications. Here are several methods to validate OpenShift YAML files locally:

### 1. Using `oc` CLI Tool

The `oc` command-line tool, which is the OpenShift CLI, provides a way to validate resource files.

1. **Install OpenShift CLI (oc)**: 
   Follow the instructions for your operating system at the [OpenShift CLI Installation](https://docs.openshift.com/container-platform/latest/cli_reference/openshift_cli/getting-started-cli.html).

2. **Validate YAML File**:
   OpenShift does not have a specific `--validate` flag like kubectl, but you can dry-run the resource which implicitly validates it.

   ```bash
   oc apply --dry-run=client -f your-openshift-resource.yaml
   ```

   This command does a client-side dry run, which checks the validity of the YAML without applying it to the cluster.

### 2. Using `kubectl` CLI Tool

Because OpenShift is built on top of Kubernetes, you can also use `kubectl` tool to validate YAML files. 

1. **Install kubectl**: 
   Follow the instructions for your operating system at the [Kubernetes Install Guide](https://kubernetes.io/docs/tasks/tools/).

2. **Validate YAML File**:
   Similar to the `oc` CLI, you can dry-run the resource which implicitly validates it.

   ```bash
   kubectl apply --dry-run=client -f your-openshift-resource.yaml
   ```

### 3. Using YAML Linter (yamllint)

While `yamllint` won't validate against OpenShift's API specs, it can catch general syntax errors in your YAML.

1. **Install yamllint**:
   ```bash
   pip install yamllint
   ```

2. **Validate YAML File**:
   ```bash
   yamllint your-openshift-resource.yaml
   ```

### 4. Using kubeval 

`kubeval` is a tool specifically designed to validate Kubernetes YAML files against the Kubernetes API schema.

1. **Install kubeval**:
   Download the appropriate binary for your operating system from the [kubeval GitHub releases page](https://github.com/instrumenta/kubeval/releases).

   Alternatively, you can install it using `brew` if you are on macOS:
   ```bash
   brew install kubeval
   ```

2. **Validate YAML File**:
   ```bash
   kubeval your-openshift-resource.yaml
   ```

### 5. Using kube-score

`kube-score` is another tool to validate Kubernetes manifests, providing recommendations for best practices.

1. **Install kube-score**:
   Download the appropriate binary from the [kube-score GitHub releases page](https://github.com/zegl/kube-score/releases).

   Alternatively, you can install it using `brew` if you are on macOS:
   ```bash
   brew install kube-score
   ```

2. **Validate YAML File**:
   ```bash
   kube-score score your-openshift-resource.yaml
   ```

### 6. Using VS Code with YAML and Kubernetes Extensions

VS Code offers a robust IDE environment with powerful extensions for YAML and Kubernetes that can validate OpenShift YAML files.

1. **Install VS Code**: 
   Download and install [VS Code](https://code.visualstudio.com/).

2. **Install Extensions**:
   - **YAML Extension**: Search for "YAML" and install the extension by Red Hat.
   - **Kubernetes Extension**: Search for "Kubernetes" and install the extension by Microsoft.

3. **Open Your YAML File**:
   Open the YAML file in VS Code. The extensions will automatically validate the syntax and offer suggestions, while the Kubernetes extension can provide additional schema validations.

### 7. Using kube-linter

`kube-linter` is a static analysis tool to check Kubernetes YAML files for potential issues and follows best practices.

1. **Install kube-linter**:
   Download it from the [kube-linter GitHub releases page](https://github.com/stackrox/kube-linter/releases).

   Alternatively, you can install it using `brew` if you are on macOS:
   ```bash
   brew install kube-linter
   ```

2. **Validate YAML File**:
   ```bash
   kube-linter lint your-openshift-resource.yaml
   ```

### Summary

- **OpenShift CLI (oc)**: Use `oc apply --dry-run=client -f yourfile.yaml`.
- **Kubernetes CLI (kubectl)**: Use `kubectl apply --dry-run=client -f yourfile.yaml`.
- **YAML Linter (yamllint)**: Use `yamllint yourfile.yaml` for general YAML syntax validation.
- **kubeval**: Use `kubeval yourfile.yaml` for schema validation.
- **kube-score**: Use `kube-score score yourfile.yaml` for best practice checks.
- **VS Code Extensions**: Install YAML and Kubernetes extensions for in-editor validation.
- **kube-linter**: Use `kube-linter lint yourfile.yaml` for static analysis and best practice checks.

Select the method that best fits your workflow and requirements. Most often, a combination of tools will provide the most comprehensive validation.
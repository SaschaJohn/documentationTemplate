
# Introduction

Index file should provide information of Ownership, responsibilities and extended responsibilities

## Ownership
 
e.g.

- Owns the delivery-channels (e.g. SFTP, HTTP, WS...) & configuration.
- Owns the receiving external events

## Responsibilities

e.g.

- Manage configuration of delivery channels
- Fanout content
- Ensure delivery of content
- Track status of delivery
- Track possible processing on receiver side
- Emit events on status change
- Filter & Route content by attributes
- Define DSL for filtering & routing
- Rate limit deliveries

## Extended Responsibility
e.g. 
- Provide a public interface to manage integrations by external parties

## How to add a new system

It seems that new systems are not discovered by backstage on schedule.
Where there subsequent updates are.

This means that new systems needs to be created manually after creation.

### Manual registration
To register a new system after creation
several stepas are necessary.

### Prepare git repo
Prepare your folder within the [git repository](https://dev.azure.com/org/project/_git/repo?path=/systems)

### Register Backstage component
Afterwards got to [Backstage -> create -> Register existing component](https://backstage.domain.com/catalog-import)

### Paste Path
Copy and paste the path to your systems catalog-info.yaml in the git repo,
e.g. https://dev.azure.com/org/project/_git/repo?path=/systems/00template/catalog-info.yaml

Press the button "Analyze" and "Import" afterwards.

### Analyze
Press the button "Analyze".
![image info](./attachments/index/analyze.png)

### Import
Press the button "Import"
![image info](./attachments/index/import.png)

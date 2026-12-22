# AB-400: Power Platform Developer — Seven-Day Study Handbook

**Exam:** Extending Microsoft Power Platform Solutions with Code and AI  
**Certification:** Microsoft Certified: Power Platform Developer Associate  
**Edition:** December 22, 2026  
**Study audience:** Senior DevOps engineers and developers new to Power Platform  
**Study commitment:** 6 hours/day × 7 days = 42 hours

> Independent study notes, not official Microsoft training or actual exam questions. Examples are instructional, use fictitious names, and have not been executed against a live tenant. A certification demonstrates knowledge; hands-on practice and troubleshooting build SME-level expertise.

## Contents

- [Exam overview and how to study](#exam-overview-and-how-to-study)
- [Day 1 — Foundations, Dataverse and security](#day-1--foundations-dataverse-and-security)
- [Day 2 — Plug-ins and custom APIs](#day-2--plug-ins-and-custom-apis)
- [Day 3 — Extending the user experience](#day-3--extending-the-user-experience)
- [Day 4 — APIs and integrations](#day-4--apis-and-integrations)
- [Day 5 — Automation and agentic AI](#day-5--automation-and-agentic-ai)
- [Day 6 — ALM, DevOps and troubleshooting](#day-6--alm-devops-and-troubleshooting)
- [Day 7 — Final revision and mock assessment](#day-7--final-revision-and-mock-assessment)
- [Portfolio project — Deployment Management Platform](#portfolio-project--deployment-management-platform)
- [Official learning resources](#official-learning-resources)

## Exam overview and how to study

AB-400 replaced PL-400. Registration for the new exam opened October 16, 2026, and PL-400 retired October 30, 2026. The official exam page lists AB-400 as available in English. Check the official page for your local appointment, exam fee, and updated policies. Microsoft lists a passing scaled score of 700; this is **not** the same as answering 70% of questions correctly.

| Exam domain | Weight | Study chapters |
| --- | --- | --- |
| Build Power Platform solutions | 15–20% | 1, 6 |
| Extend the user experience | 25–30% | 3 |
| Extend Power Platform | 35–40% | 2, 4, 5 |
| Develop integrations | 10–15% | 4, 5 |

Source: [Official AB-400 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ab-400), checked December 22, 2026. [Official exam and scheduling page](https://learn.microsoft.com/en-us/credentials/certifications/exams/ab-400/). The guide is the authoritative scope; this handbook uses original explanations and examples rather than reproducing its text.

**Study routine:** 90 min reading and explaining concepts aloud, 60 min official learning, 120 min hands-on work, 60 min fresh questions, 30 min error review. Do not skip the hands-on work if your goal is to become an SME. The one-day minimum viable project at the end can be split among the first six days. Avoid treating it as an additional 8 hours during an already full study day.

| Day | Focus | Evidence of understanding |
| --- | --- | --- |
| 1 | Architecture, data modeling, app choice and security | Explain why each component belongs in the design |
| 2 | C# plug-ins, stages, images, registration, custom APIs | Reject invalid data and derive a value before saving |
| 3 | Client scripting, PCF, code apps | Implement form warning; explain component lifecycle |
| 4 | Dataverse APIs, identity, synchronization, Azure integration | Read, update, paginate and retry safely |
| 5 | Cloud flows, agent workflows, Foundry, MCP | Model an approval workflow and a read-only agent |
| 6 | Solutions, release automation, monitoring | Export a versioned solution; explain deployment failure |
| 7 | Timed practice, remediation, readiness | Score consistently above 85% on fresh practice sets |

Target 85% on **fresh** practice assessments as a study heuristic, not a guarantee of passing. Use the official practice assessment through Microsoft AI Skills Navigator and exam sandbox. When you miss a question, write the reason and then answer a different scenario testing the same concept.

Throughout this guide, think about an internal application that tracks deployment requests. A developer submits a request, a manager approves it, and an approved request can invoke a **harmless test** Azure DevOps pipeline. No production infrastructure is changed.

## Day 1 — Foundations, Dataverse and security

### 1.1 Power Platform in simple terms

Imagine building an internal company app like constructing a house: the app is the front door, Dataverse is the filing cabinet, automation is a helper who performs routine work, and security is the lock.

| Product | What it does | Example |
| --- | --- | --- |
| Power Apps | Makes business application interfaces | Deployment request form |
| Dataverse | Managed business data, metadata, security and server logic | Stores requests and approval records |
| Power Automate | Runs workflows | Send approval notification |
| Power Pages | Builds external-facing sites | Partner support form |
| Power BI | Analyzes and visualizes data | Deployment statistics |
| Copilot Studio | Creates conversational/task agents | Answer questions about deployment status |

Microsoft Fabric is useful for analytics DevOps, but not a principal AB-400 exam domain. Keep it for the longer-term SME roadmap.

```mermaid
flowchart TD
  User[Engineer or manager] --> App[Power Apps]
  App --> DV[(Dataverse)]
  DV --> Plugin[C# server-side logic]
  DV --> Flow[Power Automate approval]
  Flow --> API[Approved integration]
  API --> ADO[Azure DevOps test pipeline]
  ADO --> DV
  DV --> Agent[Read-only status agent]
```

The arrows are conceptual: plug-ins execute in the Dataverse request pipeline; they are not a separate database.

### 1.2 Choose the right app

| App type | Starting point | Best example |
| --- | --- | --- |
| Canvas | Custom screen layout, Power Fx | Mobile request entry; multiple supported data sources |
| Model-driven | Dataverse tables, forms, views, relationships | Manager portal with structured records |
| Code app | Code-first web UI using JavaScript/TypeScript | Fully custom dashboard using supported Power Platform connections |
| Power Pages | Web pages with access configured for external users | Supplier-facing submission site |

Canvas apps need not use Dataverse. Model-driven apps require it. A PCF component extends an app; a code app is a whole application. Generative pages and interactive agent experiences are other possible UI extension points; select them based on the supported experience, not simply because AI is available.

**Exam trap:** If the requirement is already achievable with a built-in view, form, business rule or command, do not introduce custom code unnecessarily.

### 1.3 Environments, publishers and solutions

An environment is a boundary for apps, connections, configuration and optionally Dataverse data. Separate DEV, TEST/UAT and PROD; these are lifecycle labels, not the product's environment-type enumeration. Actual types include developer, sandbox, production, trial and default environments.

A solution groups deployable components. It can contain table definitions, forms, views, apps, flows, plug-in assemblies and steps, security roles, environment variables, custom APIs and connection references. Business record data is not generally transported just by importing a solution.

A publisher identifies the owner of customizations and sets a prefix. For this project, choose `edm`; an Environment text column might be named `edm_environment`. Logical names are used by code, not the friendly display names.

- **Unmanaged solution**: editable source used in DEV.
- **Managed solution**: release artifact for downstream environments. Managed properties and layering determine editability.
- **Environment variable**: environment-specific configuration, such as an API base URL.
- **Connection reference**: binds a solution-aware component to a connection in the target environment.

See Day 6 for layers, dependencies, imports and deployment automation.

### 1.4 Dataverse table types

Think of Dataverse as a filing cabinet with built-in access control, relationships, metadata, auditing, APIs and event processing.

| Requirement | Select |
| --- | --- |
| Ordinary relational business records | Standard table |
| Data must stay in supported external source | Virtual table |
| High-volume scalable event or telemetry records; applicable feature constraints accepted | Elastic table |
| Email, task, appointment, phone call | Activity table |
| Use a service directly without modeling it as a Dataverse table | Connector |

Virtual tables have provider-dependent operations, security and features. Elastic tables are backed by Azure Cosmos DB technology and differ from standard tables in transactional and other capabilities. Check supported features before selecting.

| Familiar SQL term | Dataverse term |
| --- | --- |
| Row | Record |
| Table | Entity (older terminology) |
| Column | Attribute (older terminology) |
| Primary key | Row GUID |
| Foreign-key reference | Lookup |
| Unique business ID | Alternate key |

### 1.5 Relationships and data types

One department can have many employees (1:N). Many employees relate to one department (N:1). Many employees may belong to many projects (N:N).

```mermaid
erDiagram
  APPLICATION ||--o{ DEPLOYMENT_REQUEST : has
  DEPLOYMENT_REQUEST ||--o{ APPROVAL : receives
  DEPLOYMENT_REQUEST ||--o{ DEPLOYMENT_LOG : generates
```

A lookup stores a reference to another row, not simply its display text. Understand relationship cascading (assign, share, delete, etc.) and check whether parental or referential behavior matches the business policy before enabling it.

| Column type | Example | SDK representation |
| --- | --- | --- |
| Text | Change ticket | string |
| Whole number | Retry count | int |
| Currency | Cost | Money |
| Choice | Deployment status | OptionSetValue |
| Yes/No | Approval flag | bool |
| Lookup | Related application | EntityReference |
| Date and time | Request time | DateTime |
| Unique identifier | Deployment ID | Guid |

Choice fields are not the same as text; code generally uses the option's underlying numeric value or generated typed enum. Date-time behavior matters: local time, user-local conversion and time-zone-independent behavior have different effects.

### 1.6 Power Fx fundamentals

Power Fx is a formula language similar to Excel. In these examples, `Deployments` is a hypothetical data source with a **text** Status column.

```powerfx
If(Amount > 5000, "Director approval", "Manager approval")
Filter(Deployments, Status = "Failed")
LookUp(Deployments, Name = "Payment API")
Patch(Deployments, Defaults(Deployments), {Name: "Payment API", Status: "Draft"})
Navigate(DetailsScreen)
```

- `Filter` produces a table of matching records.
- `LookUp` produces the first matching record (or a reduction if specified).
- `Patch` creates or updates data.
- `Navigate` changes a canvas-app screen.
- `Set` defines/updates a global variable; `UpdateContext` is for screen context; collections store tables in app memory.

**Delegation:** Imagine a million records and a search for failed deployments. A delegable filter is processed by the data source. A nondelegable formula can process only an initial subset locally: usually 500 rows by default with a configurable maximum of 2,000. That can produce incorrect results. Increasing the limit is not a scalable fix. The data source, operator, data type and expression all affect delegation. Watch for warnings and test with large data.

### 1.7 Dataverse security: identity, permission, scope

Authentication is proving who you are. Authorization is determining what you can do. Imagine an office badge: the badge confirms identity; the door permissions determine rooms you can enter.

Security roles grant operation privileges, such as Create, Read, Write, Delete, Append, Append To, Assign and Share. A user can receive privileges from multiple roles, teams and applicable sharing. Choose least privilege.

| Privilege | Meaning |
| --- | --- |
| Create/Read/Write/Delete | CRUD operations |
| Append | Attach this record to another |
| Append To | Permit another record to attach to this one |
| Assign | Change record ownership |
| Share | Give access to a record |

To associate an Employee with a Department, Employee generally needs Append and Department needs Append To, plus relevant access to both records. Think "attach this" versus "attach to that."

Business units organize security boundaries. For user/team-owned tables, access levels include:

| Level | Scope |
| --- | --- |
| User (Basic) | Own and applicable shared/team records |
| Business Unit (Local) | Relevant unit's records |
| Parent: Child (Deep) | Relevant unit and its descendants |
| Organization (Global) | Records across the organization |

Organization-owned tables have different ownership/access options. Modern business unit and team arrangements can change effective access; diagnose the actual row ownership and cumulative grants rather than assuming only a user's home department matters.

**Owner teams** can own records and have security roles. **Access teams** grant collaboration on specific records and do not own them or have directly assigned roles. Row sharing grants access to a specific record. Use column security profiles for sensitive columns (Read/Create/Update). Hiding a form control is not security.

**Data policies (DLP)** govern which connectors can be combined or used, using business/non-business/blocked classifications and supported controls. They are not record-level access rules. Managed Environments provide governance and administration features. Evaluate tenant policies and licensing before deploying. For app sharing, the app and underlying data access must both be configured.

### 1.8 Application identities

| Identity term | Meaning |
| --- | --- |
| App registration | Application definition in Entra ID |
| Service principal | Application identity in a tenant |
| Dataverse application user | Representation of supported application identity in an environment |
| Managed identity | Azure-managed identity for supported services |
| Workload identity federation | Credential exchange via trust instead of stored long-lived secrets |

A pipeline can successfully obtain a token yet receive access denied from Dataverse if its application user is missing security roles. Configure the correct identity separately in the correct environment and grant only necessary privileges.

### 1.9 Decide where business logic lives

| Requirement | Best starting approach |
| --- | --- |
| Simple supported no-code form logic | Business rule |
| Complex form behavior | JavaScript Client API |
| Canvas interaction and formulas | Power Fx |
| Enforce complex data validation for API and app callers | Synchronous Dataverse plug-in |
| Background Dataverse event handling | Async PostOperation plug-in |
| Approval, notification, multi-service orchestration | Power Automate |
| Long-running or external compute | Azure Functions |
| Expose a reusable Dataverse command | Custom API |
| Consume an external API | Custom connector |
| Reusable visual control | PCF |
| Natural-language summarization | Grounded AI agent with guardrails |

Business rules have form, all-form or table/entity scopes; permitted actions depend on the target. A table-scope rule can enforce supported server-side logic. Client-side JavaScript cannot protect direct API operations.

Deterministic logic produces predictable outcomes for the same relevant inputs/configuration. Use it for approval enforcement, permissions and risk calculations. Generative AI is non-deterministic; use it for summarizing notes or interpreting natural language, not as a substitute for authoritative approval rules.

**Mini exercise:** A requester must submit a change ticket before creating any PROD request. Show an immediate warning in the form with JavaScript, but enforce the requirement in a synchronous server plug-in. The form warning helps UX; the server rule protects all ordinary entry points.

### Day 1 recall

1. What table type reads external records without normal replication? Virtual table.
2. What ensures an API caller cannot bypass a complex validation rule? Server-side logic such as a synchronous plug-in.
3. What is the difference between a connection reference and an environment variable? Connection binding versus configuration value.
4. Does hiding a salary field protect it from API access? No; configure appropriate column/record security.
5. Why might a search return only part of the data? A nondelegable formula may process a limited local subset.

Resources: [Dataverse developer documentation](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/); [Delegation](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/delegation-overview); [Power Platform security](https://learn.microsoft.com/en-us/power-platform/admin/wp-security).

---

## Day 2 — Plug-ins and custom APIs

### 2.1 What a plug-in does

A plug-in is custom server-side .NET code (often C#) executed in response to a Dataverse message. Imagine a guard at the database entrance: regardless of whether the request comes from Power Apps, a flow or an API, the same registered validation can execute.

A message is an operation: Create, Update, Delete, Retrieve, RetrieveMultiple, Associate or Disassociate. A registration step associates code with a message, table, stage and execution mode. Registering only Create does not automatically cover Update.

### 2.2 Execution pipeline: the essential mental model

Imagine a pizza order: the restaurant checks whether the order is allowed; the chef prepares the ingredients; the oven cooks it; the restaurant packages it; a driver delivers later.

```mermaid
flowchart TD
  R[Dataverse request] --> PV[10 PreValidation: reject invalid request]
  PV --> PO
  subgraph TX[Original database transaction]
    PO[20 PreOperation: modify Target]
    PO --> MO[30 MainOperation: core operation]
    MO --> POST[40 Synchronous PostOperation: related transactional logic]
  end
  POST --> C[Commit]
  C --> ASYNC[40 Asynchronous PostOperation: background work]
```

This diagram represents a typical initial operation. PreValidation can be inside an already-existing transaction when a nested operation triggers it. The execution context's `IsInTransaction` tells you the actual state.

| Stage | Main use | Typical transaction behavior |
| --- | --- | --- |
| 10 PreValidation | Reject invalid operations early | Usually outside initial transaction |
| 20 PreOperation | Set/change incoming attributes directly | Inside transaction |
| 30 MainOperation | Dataverse carries out the core operation | Platform-controlled for ordinary CRUD; custom API main implementation is a special case |
| 40 synchronous PostOperation | Work after core operation, e.g., related record that must commit atomically | Inside transaction |
| 40 asynchronous PostOperation | Deferred notifications/processing | Outside original transaction |

**Memory line:** Reject → Prepare → Save → React → Commit → Background.

- Need to reject invalid data as early as possible? PreValidation.
- Need to change the very row being saved? PreOperation, set Target attribute; do not issue another unnecessary Update.
- Need the generated record ID in a related audit operation? PostOperation.
- Want to avoid user waiting for nonessential work? Asynchronous PostOperation or appropriate external job.
- A synchronous plug-in error inside the transaction can roll back the original operation; an async error cannot undo the already-committed original operation.

### 2.3 Code, explained from scratch

A complete illustrative plug-in class for a **Create** step on `edm_deploymentrequest`. It assumes Environment and Change Ticket are text columns. Compile against the current supported Dataverse plug-in framework and SDK, then register on synchronous PreValidation. The logical names are examples, not an exported solution.

```csharp
using System;
using Microsoft.Xrm.Sdk;

public sealed class ValidateCreateRequest : IPlugin
{
    public void Execute(IServiceProvider serviceProvider)
    {
        var context = (IPluginExecutionContext)serviceProvider
            .GetService(typeof(IPluginExecutionContext));

        var trace = (ITracingService)serviceProvider
            .GetService(typeof(ITracingService));

        if (context.MessageName != "Create" ||
            context.PrimaryEntityName != "edm_deploymentrequest" ||
            !context.InputParameters.Contains("Target") ||
            !(context.InputParameters["Target"] is Entity target))
            return;

        string environment = target.GetAttributeValue<string>("edm_environment");
        string ticket = target.GetAttributeValue<string>("edm_changeticket");

        trace.Trace("ValidateCreateRequest; Message={0}", context.MessageName);

        if (string.Equals(environment, "PROD", StringComparison.OrdinalIgnoreCase)
            && string.IsNullOrWhiteSpace(ticket))
        {
            throw new InvalidPluginExecutionException(
                "A change ticket is required for PROD requests.");
        }
    }
}
```

| Code | Meaning |
| --- | --- |
| `IPlugin` | Interface implemented by a plug-in |
| `Execute(IServiceProvider)` | Entry point called by Dataverse |
| `IPluginExecutionContext` | Information about triggering operation |
| `InputParameters["Target"]` | Incoming row or reference, depending on operation |
| `Entity.GetAttributeValue<T>()` | Read typed attribute; absent attribute returns default |
| `ITracingService` | Writes diagnostics |
| `InvalidPluginExecutionException` | Controlled plug-in error, can reject synchronous request |

**Important limitation:** This example validates Create only. In a real project, register a separate Update handler for relevant attributes and combine the submitted changes with a registered pre-image. Otherwise a user might create a DEV request and later change it to PROD without a ticket.

### 2.4 Target, pre-images and post-images

Target is the input for the operation, not a complete snapshot of the record. Update generally includes only submitted attributes. Delete's Target is typically an EntityReference, not a full Entity. Create and Update normally use Entity.

| Before (pre-image) | Update Target | After (post-image) |
| --- | --- | --- |
| Environment: PROD | Change Ticket: CHG1002 | Environment: PROD |
| Change Ticket: CHG1001 | (Environment absent) | Change Ticket: CHG1002 |

Pre-image = registered selected columns before core operation. Post-image = registered selected columns after core operation in supported PostOperation steps.

| Message | Pre-image | Post-image |
| --- | --- | --- |
| Create | No | Yes, supported PostOperation |
| Update | Yes | Yes, supported PostOperation |
| Delete | Yes | No |

A common bug is treating an absent Target attribute as an explicitly cleared value. Check attribute presence. With a registered alias `Before`, resolve effective values:

```csharp
// Inside an Update step after checking Target is Entity.
// Register a pre-image "Before" containing both relevant columns.
Entity before = context.PreEntityImages["Before"];
string env = target.Contains("edm_environment")
    ? target.GetAttributeValue<string>("edm_environment")
    : before.GetAttributeValue<string>("edm_environment");
string ticket = target.Contains("edm_changeticket")
    ? target.GetAttributeValue<string>("edm_changeticket")
    : before.GetAttributeValue<string>("edm_changeticket");

if (string.Equals(env, "PROD", StringComparison.OrdinalIgnoreCase)
    && string.IsNullOrWhiteSpace(ticket))
    throw new InvalidPluginExecutionException("A PROD request requires a change ticket.");
```

For a risk-calculation Create or Update PreOperation step, after resolving the effective environment:

```csharp
target["edm_risk"] = env == "PROD" ? "High"
                   : env == "QA" ? "Medium" : "Low";
```

Assumes text fields, known environment values, and correct step registration. A Choice field would require an OptionSetValue. Do not store or trust a user-entered approval bit as proof of approval.

### 2.5 Registration, context and organization service

A compiled assembly contains classes. Register the assembly and steps using supported developer tooling (Plug-in Registration Tool or Power Platform Tools); add assembly and related step/image components to the solution for ALM. Follow the current SDK project, signing, assembly/package and target-framework instructions.

| Setting | Example |
| --- | --- |
| Primary entity | edm_deploymentrequest |
| Message | Update |
| Stage | PreValidation |
| Mode | Synchronous |
| Filtering attributes | edm_environment, edm_changeticket |
| Image alias and columns | Before: environment, change ticket |
| Execution order | 10 (lower values first at same stage) |
| Run in user's context | Calling user or specifically configured authorized user |

Filtering attributes trigger when a matching field is **present** in the update payload, not only when it changes. Compare pre-image with new value when necessary. Do not set the primary key as a filtering attribute. Avoid depending on ordering for steps with equal rank.

| Context member | Purpose |
| --- | --- |
| MessageName / PrimaryEntityName / PrimaryEntityId | What and where |
| Stage / Mode / IsInTransaction | How and when |
| UserId / InitiatingUserId | Effective user vs original initiator |
| Depth / ParentContext | Nested execution diagnostics |
| SharedVariables | Share information between appropriate steps in context chain |
| InputParameters / OutputParameters | Request and available response |
| PreEntityImages / PostEntityImages | Registered before/after records |
| CorrelationId | Correlate troubleshooting events |

Use `IOrganizationService` for Dataverse operations inside a plug-in:

```csharp
var factory = (IOrganizationServiceFactory)serviceProvider
    .GetService(typeof(IOrganizationServiceFactory));
IOrganizationService service = factory.CreateOrganizationService(context.UserId);

// Add using Microsoft.Xrm.Sdk.Query;
// relatedId is a Guid from a validated reference.
Entity record = service.Retrieve(
    "edm_deploymentrequest", relatedId,
    new ColumnSet("edm_environment", "edm_changeticket"));
```

The service provides Create, Retrieve, RetrieveMultiple, Update, Delete, Associate, Disassociate, and Execute. Use the effective user unless a deliberately designed and reviewed impersonation scenario requires another identity. Calling as a privileged account can bypass intended record access.

### 2.6 Troubleshoot and optimize

- Trace meaningful stages, identifiers and exceptions without logging secrets or confidential records. Trace log settings include Off, Exception and All; use All selectively to avoid unnecessary cost/volume.
- Plug-in Profiler can capture and replay supported execution scenarios. Inspect registration and image aliases first.
- Avoid recursion: updating the same row in a PostOperation Update step can trigger itself. Modify Target in PreOperation, use filtering and compare values to make behavior idempotent.
- Do not use `Depth > 1` as your only guard; valid nested operations exist.
- Keep classes stateless; Dataverse can reuse instances. Do not retain per-request context or services as shared mutable fields.
- Select only needed columns, use images, avoid unnecessary Retrieve and parallel calls, minimize external HTTP calls and use bounded timeouts.
- Do not run slow external work inside a synchronous transaction. Dataverse online plug-in runtime has strict execution limits (normally a two-minute ceiling); design for much shorter execution.
- For a transient fault in an asynchronous plug-in use the documented retry mechanism where appropriate; retries must not create duplicate side effects.

### 2.7 Custom API and business events

A Dataverse custom API defines a named operation such as `edm_ApproveDeployment`, implemented with plug-in code. It can define typed request parameters and response properties. Custom API main-operation code accesses parameters via InputParameters and sets output values via OutputParameters.

| Setting | Meaning |
| --- | --- |
| Unique name | Publisher-prefixed operation |
| Binding | Global, entity or entity collection |
| Is Function | GET function without side effects; otherwise POST action |
| Plug-in Type | Implementation |
| Execute Privilege Name | Required privilege when configured |
| Allowed Custom Processing Step Type | Whether additional sync/async/no processing steps may extend operation |

For an approval operation, validate caller authorization and current record status, verify that the approver is allowed to approve that particular request, and reject repeated or invalid transitions. Do not trust an arbitrary client-supplied manager name. A custom API is not the same as a custom connector. A business event is a contract for notifying downstream consumers of domain activity; a custom API can define a custom business event and allow asynchronous subscribers as supported. Use standard events or a well-defined business event when consumers need to react without depending on internal field changes.

### 2.8 Managed identity for plug-ins

When a plug-in needs to access a supported Azure service, configure the platform's plug-in managed identity feature and give the corresponding identity permissions on the resource. The plug-in uses the managed identity service to acquire a resource-scoped token instead of storing a client secret. Distinguish this from assigning a Dataverse security role to a pipeline application user.

Example flow: plug-in → managed identity token for Azure resource → Azure Key Vault or Storage with applicable RBAC. Exact identity attachment and token audience are deployment-specific. Refer to the supported setup guide before implementing; don't assume every external connector supports secretless auth.

### Day 2 recall

- Reject early: PreValidation (10).
- Change Target directly: PreOperation (20).
- Core operation: MainOperation (30).
- Create related atomic row: synchronous PostOperation (40).
- Deferred processing: asynchronous PostOperation (40).
- Old values: pre-image. New values after operation: post-image.
- Field included in update: filtering attributes; value changed: compare.
- Controlled synchronous error: InvalidPluginExecutionException.
- Diagnostic service: ITracingService.
- Custom named operation: custom API.

Practice: Explain what happens if a synchronous PostOperation audit insert fails versus an asynchronous audit insert. The former can roll back the original transaction; the latter leaves the original commit and requires error handling/retry of deferred work.

Resources: [Event framework](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/event-framework), [Write plug-ins](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/write-plug-in), [Filtering attributes](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/best-practices/business-logic/include-filtering-attributes-plugin-registration), [Custom APIs](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/custom-api).

---
## Day 3 — Extending the user experience

This is a large exam domain. You should be able to choose the right extension and recognize the APIs from code snippets.

### 3.1 Model-driven forms and client scripting

Events are something that happens: OnLoad when a form opens, OnChange when a column change event occurs, OnSave during saving. A web resource can store a JavaScript library. Add that library to the form, register the function on the correct event, and pass the execution context. Alternatively register event handlers dynamically using methods such as addOnChange/removeOnChange when justified; avoid duplicate registration on repeated loads.

A row's attribute represents data. A control represents how a field appears.

| Need | Client API |
| --- | --- |
| Access current form | executionContext.getFormContext() |
| Read data | formContext.getAttribute(name).getValue() |
| Set data | attribute.setValue(value) |
| Change required level | attribute.setRequiredLevel("required") |
| Hide a control | control.setVisible(false) |
| Disable a control | control.setDisabled(true) |
| Display/remove warning | formContext.ui.setFormNotification / clearFormNotification |
| Trigger OnChange handlers after setting value | attribute.fireOnChange() |
| Cancel a save in supported handler | executionContext.getEventArgs().preventDefault() |

A value set programmatically with setValue does not automatically run the OnChange event; call fireOnChange if needed. A column may have multiple controls or may not be present on a given form. Null-check. Do not use deprecated Xrm.Page in new code.

**Illustrative JavaScript web resource:** assumes text Environment and Change Ticket columns, form includes both, and client-side behavior is supplemented by server validation.

```javascript
function validateDeployment(executionContext) {
  const form = executionContext.getFormContext();
  const env = form.getAttribute("edm_environment");
  const ticket = form.getAttribute("edm_changeticket");
  if (!env || !ticket) return;

  const prod = (env.getValue() || "").toUpperCase() === "PROD";
  ticket.setRequiredLevel(prod ? "required" : "none");

  if (prod) {
    form.ui.setFormNotification(
      "Production deployments require a change ticket and approval.",
      "WARNING", "production_warning");
  } else {
    form.ui.clearFormNotification("production_warning");
  }
}
```

Register on OnLoad and environment OnChange, with "pass execution context" enabled. Test DEV, QA, PROD and blank values. Choice columns return numeric options, not their labels; use the numeric value for logic.

### 3.2 Client API, Web API, commands and navigation

```javascript
async function loadAccount(accountId) {
  try {
    const account = await Xrm.WebApi.retrieveRecord(
      "account", accountId, "?$select=name");
    await Xrm.Navigation.openAlertDialog({ text: account.name });
  } catch (error) {
    await Xrm.Navigation.openAlertDialog({ text: "Unable to retrieve account." });
    console.error(error.message);
  }
}
```

Here accountId must be a valid GUID. The current user's privileges and supported client capabilities apply. Use Xrm.WebApi createRecord, retrieveRecord, retrieveMultipleRecords, updateRecord and deleteRecord for normal operations. Follow returned nextLink for paging. Use Xrm.Navigation.openForm for record forms, navigateTo for supported page types, openConfirmDialog for confirmation, and openAlertDialog for messages. For save events, understand synchronous versus supported asynchronous event handlers; avoid treating an unawaited promise as completed validation.

Commands: configure app command bar buttons using modern commanding, Power Fx visibility/action formulas or supported JavaScript actions. Example: show Approve only when request is Pending and authorized user appears eligible. This is a user-experience improvement; the server must independently enforce actual authorization and transitions. A JavaScript command handler may receive form context via a primary control parameter rather than the ordinary form event execution context. Match the registration contract.

### 3.3 PCF: build custom components

PCF (Power Apps Component Framework) lets developers implement reusable UI with TypeScript, HTML, CSS and optionally React. Think of a custom control as a LEGO piece that can be reused in different app screens.

| Kind | Example |
| --- | --- |
| Field code component | Risk indicator for one column |
| Dataset code component | Interactive deployment list/grid |

Project structure: ControlManifest.Input.xml describes metadata and the input/output contract; index.ts implements component interfaces; generated ManifestTypes.d.ts comes from the manifest; CSS and resources style the control; package.json manages dependencies. Standard and virtual React controls differ in their rendering model; use the correct generated interface and signatures.

| Method | Meaning |
| --- | --- |
| init | Initialize DOM/resources, register event listeners and save callback |
| updateView | React to changed property bag, layout, data or context |
| notifyOutputChanged | Callback to tell framework that user changed an output |
| getOutputs | Return current output when framework requests |
| destroy | Remove listeners, cancel work, release resources |

```mermaid
flowchart LR
  I[init] --> U[updateView]
  U --> E[User changes value]
  E --> N[notifyOutputChanged]
  N --> O[getOutputs]
  O -. May trigger .-> U
  U -. Component removed .-> D[destroy]
```

Example: a custom rating control receives 3, user selects 5, the component stores 5 and invokes notifyOutputChanged. The framework retrieves 5 via getOutputs. When the host changes the value, updateView refreshes the UI. Do not fire notifyOutputChanged indiscriminately from updateView or create infinite update loops.

**Manifest property example** (a fragment, not a complete manifest):

```xml
<property name="rating"
          display-name-key="Rating"
          description-key="Risk rating"
          of-type="Whole.None"
          usage="bound"
          required="true" />
```

Property usage: input = host supplies value; bound = bound to underlying data and can participate in output; output = returned to host where supported. A dataset declaration describes a collection of data, with supported paging/filtering APIs.

**Illustrative standard field PCF logic** (assumes generated IInputs/IOutputs from the above property; project scaffold provides imports and resources):

```typescript
import { IInputs, IOutputs } from "./generated/ManifestTypes";

export class RiskRating implements ComponentFramework.StandardControl<IInputs, IOutputs> {
    private input!: HTMLInputElement;
    private value = 0;
    private notify!: () => void;

    private onInput = (): void => {
        this.value = Number(this.input.value);
        this.notify();
    };

    public init(
        context: ComponentFramework.Context<IInputs>,
        notifyOutputChanged: () => void,
        state: ComponentFramework.Dictionary,
        container: HTMLDivElement
    ): void {
        this.notify = notifyOutputChanged;
        this.input = document.createElement("input");
        this.input.type = "range";
        this.input.min = "0";
        this.input.max = "5";
        this.input.setAttribute("aria-label", "Risk rating");
        this.input.addEventListener("input", this.onInput);
        container.appendChild(this.input);
    }

    public updateView(context: ComponentFramework.Context<IInputs>): void {
        this.value = context.parameters.rating.raw ?? 0;
        this.input.value = String(this.value);
        this.input.disabled = context.mode.isControlDisabled;
    }

    public getOutputs(): IOutputs {
        return { rating: this.value };
    }

    public destroy(): void {
        this.input.removeEventListener("input", this.onInput);
    }
}
```

Use the framework context rather than unsupported globals. Device APIs can access supported device features; Utility supports platform utility operations; Web API supports data operations in supported app hosts. API availability varies by host (canvas vs model-driven), manifest feature declarations, and runtime; do not assume Xrm is available inside PCF. For a dataset component, consider paging, sorting and filtering; don't load every row into memory.

Typical local workflow (verify installed CLI help and prerequisites):

```bash
pac pcf init --namespace Edm --name RiskRating --template field
npm install
npm run build
npm start
# Dev environment only after authentication:
pac pcf push --publisher-prefix edm
```

The local harness simulates host behavior but does not prove every Dataverse operation or production capability. For a release, reference the PCF project from a solution project or use supported solution packaging; build and import into a test environment, configure the component on a supported field or dataset, publish and validate. Review accessibility, keyboard interaction and performance.

### 3.4 Code apps, generative pages and agent experiences

A code app is a complete code-first business web application hosted through the Power Apps platform, rather than one reusable visual field. React/Vue/TypeScript are typical choices. Use current Power Apps SDK/tooling and supported connections; a fully custom web application may have requirements or limitations not present in canvas apps.

Workflow:
1. Confirm admin enables code apps for the environment and you have permissions/licensing.
2. Scaffold a local web project; install the supported Power Apps code-app tooling/SDK.
3. Authenticate to the intended dev environment and initialize the app against it.
4. Add connections and Dataverse data sources using supported tooling. Generate or reference the typed data-access layer. Use metadata to discover logical names, choices and supported operations.
5. Use supported SDK methods for CRUD and Dataverse actions/functions. For automation, add supported flow connections and agent integration; consume results and display errors safely.
6. Use environment-specific configuration instead of embedding URLs and credentials.
7. Build locally, test with sample data, push/package the application through supported CLI/solution workflows; share app and verify separate data permissions.
8. Review CSP, monitoring and resource utilization; deploy to test before PROD.

Do not copy old experimental CLI commands into a pipeline without checking [current code apps docs](https://learn.microsoft.com/en-us/power-apps/developer/code-apps/overview). Feature names, supported connectors, APIs and project setup may change.

**CSP (Content Security Policy)** restricts what external content/scripts/connections a browser may load. Configure allowed sources narrowly where supported; investigate blocking in browser console rather than disabling protection globally. A CSP error is not fixed by granting Dataverse row permissions.

**Monitoring:** use Power Apps Monitor and browser developer tools to inspect network, errors and performance; configure Application Insights for supported telemetry, including correlation IDs, failures and timing. Avoid capturing access tokens or sensitive payloads. Reduce repeat API calls, debounce search, paginate, cache safe non-sensitive data appropriately, lazy-load heavy components and profile bundle size.

Generative pages are AI-assisted page creation for supported model-driven experiences. Use them when suitable, reviewing generated UI, data permissions and behavior. Interactive agents and MCP app widgets may offer task-oriented interactive UI in supported hosts; choose them for conversational workflows with a structured interactive experience instead of replacing deterministic forms or permissions.

### 3.5 Power Fx refresh and traps

```powerfx
Set(CurrentEnvironment, "PROD");
UpdateContext({ShowWarning: true});
```

```powerfx
IfError(
    Patch(Deployments, Defaults(Deployments), {Name: "Payment API"}),
    Notify("Save failed", NotificationType.Error),
    Notify("Save successful", NotificationType.Success)
)
```

Use the correct schema and compatible branch types; regional formula separators can differ. Use collections for appropriate local data, not as a replacement for scalable delegated searches. A local ClearCollect of large remote data may be limited/nondelegable.

### Day 3 recall

- Data: attribute. Presentation: control. Security: server permissions.
- Client event: OnLoad / OnChange / OnSave.
- Modern context: getFormContext. Dataverse client CRUD: Xrm.WebApi.
- Custom reusable component: PCF. Whole code-first application: code app.
- PCF start/refresh/return/cleanup: init/updateView/getOutputs/destroy.
- Output notification: notifyOutputChanged.
- Manifest: property types, usage and interface contract.
- Browser resource policy: CSP. Diagnostics: Monitor, browser dev tools and Application Insights.

Resources: [Client API reference](https://learn.microsoft.com/en-us/power-apps/developer/model-driven-apps/clientapi/reference), [PCF overview](https://learn.microsoft.com/en-us/power-apps/developer/component-framework/overview), [Code apps](https://learn.microsoft.com/en-us/power-apps/developer/code-apps/overview).

---

## Day 4 — APIs and integrations

### 4.1 Dataverse Web API and SDK

An API is like a waiter: you request something through a defined contract and receive the result. Dataverse Web API is REST/OData v4. The .NET SDK uses typed requests, Entity records and organization service abstractions. Python developers can use the supported Dataverse Python SDK for its available operations or HTTP-based Web API clients. Review the installed SDK version rather than assuming parity with .NET.

Base address: `https://<organization>.crm.dynamics.com/api/data/v9.2/`. Use actual environment URL and EntitySetName from metadata; the entity set is not necessarily just the plural logical name. All examples use fictitious records.

| HTTP verb | Purpose |
| --- | --- |
| GET | Retrieve a row, query rows, invoke a function |
| POST | Create or invoke action |
| PATCH | Update or upsert |
| DELETE | Delete |

```http
GET /api/data/v9.2/accounts?$select=name&$top=10
Authorization: Bearer <access-token>
Accept: application/json
```

```http
POST /api/data/v9.2/accounts
Content-Type: application/json

{"name":"Example Account"}
```

```http
PATCH /api/data/v9.2/accounts(<account-guid>)
If-Match: *
Content-Type: application/json

{"name":"Updated Example"}
```

The If-Match wildcard prevents an update request from becoming an accidental create. POST/PATCH may return 204 without a response body; a return-representation preference changes supported response behavior.

### 4.2 OData query options

| Option | Purpose |
| --- | --- |
| $select | Pick columns |
| $filter | Match rows |
| $orderby | Sort |
| $top | Limit total results |
| $expand | Include related data through a navigation property |
| $count | Request a count, subject to service behavior/limits |

```http
GET /api/data/v9.2/edm_deploymentrequests?$select=edm_name,edm_status&$filter=edm_status eq 'Failed'&$orderby=createdon desc&$top=10
```

Assumes hypothetical text status. For Choices, use underlying numeric value. Operators: eq, ne, gt, ge, lt, le, and, or. Quote/escape input appropriately rather than concatenate untrusted strings into a query. Use metadata and navigation properties for relationships. Set a lookup using its supported OData bind annotation and actual navigation-property/entity-set names.

Use returned `@odata.nextLink` to retrieve subsequent pages; treat it as opaque and do not change paging tokens. With FetchXML (XML query language) you can build Dataverse-specific queries and aggregates; QueryExpression is a .NET SDK query object. Choose the simplest supported query for the task. Avoid retrieving all columns.

### 4.3 OAuth and error diagnosis

Delegated authentication acts on behalf of a signed-in user. Application/client-credentials authentication is for unattended services. A Dataverse application user maps the Entra identity into the target environment and must have the appropriate roles. Prefer supported federation, managed identity or certificate approaches instead of storing long-lived secrets; verify the selected API/connector supports that method.

Conceptual client credentials token request:
```text
POST https://login.microsoftonline.com/<tenant>/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
client_id=<app-id>
client_secret=<secret-from-approved-secure-store>
scope=https://<organization>.crm.dynamics.com/.default
```

Use an SDK authentication library such as MSAL or Azure Identity where suitable. Never commit actual tokens, secrets or client credentials. Check tenant, issuer, audience/scope, token expiry, application user and roles in the target environment.

| Status | Likely meaning | Response |
| --- | --- | --- |
| 200/201/204 | Success | Handle body only when present |
| 400 | Invalid request | Check schema, syntax and types |
| 401 | Authentication issue | Verify token/identity |
| 403 | Authorization issue | Verify application user, privilege, row access, policy |
| 404 | Missing resource / wrong endpoint | Verify entity set, ID, URL |
| 412 | Precondition failed | Handle ETag conflict/conditional request |
| 429 | Service protection throttling | Respect Retry-After |
| 5xx | Service/transient failure possible | Bounded, safe retry and diagnostics |

### 4.4 Reliability, concurrency, bulk work

HTTP 429 signals throttling. Wait the server-provided Retry-After period before retrying. If appropriate for other transient failures, use capped exponential backoff with jitter; do not retry malformed requests or permission errors blindly. Limit concurrency. Make side-effecting work idempotent.

**Optimistic concurrency:** Read record and its ETag, then submit PATCH with that exact ETag in If-Match. If another writer changed the row, a supported optimistic-concurrency operation can fail with 412; retrieve latest state and reconcile rather than overwrite silently.

If-Match: * prevents an accidental insert. If-None-Match: * prevents an accidental update in an upsert request.

**Alternate key:** unique external business identifier such as a synthetic deployment ID. An upsert creates a row if absent or updates an existing row if present.

```http
PATCH /api/data/v9.2/edm_deploymentrequests(edm_externalid='BUILD-1001')
Content-Type: application/json

{"edm_status":"Completed"}
```

The alternate key must be defined, active and valid; special characters can have constraints. An alternate key prevents duplicate rows but does not automatically prevent duplicate emails or deployments. Introduce a distinct idempotency key and safe state transition for those operations.

For large data writes:
- Use supported bulk messages such as CreateMultiple/UpdateMultiple/UpsertMultiple when appropriate and supported for the table; behavior for elastic and standard tables differs.
- For .NET client batch operations, distinguish ExecuteMultiple (batching independent requests) and ExecuteTransaction (transactional set). Web API $batch with a change set supports atomic changes subject to platform constraints.
- Avoid batch and parallel request patterns inside plug-ins. Use a client/external worker. Select appropriate batch size and retry strategy.
- For supported long-running server operations, background operations let callers defer work and check status; do not assume arbitrary synchronous plug-in code can be run indefinitely in the background.

### 4.5 Change tracking and synchronization

A full initial export can be expensive. Change tracking allows an enabled table's supported APIs to return changes since a previous synchronization token.

1. Enable change tracking where supported.
2. Perform an initial query with change tracking requested; process all pages.
3. Save the returned delta link (Web API) or data version/token (SDK).
4. On the next sync, use that token/link and process added, changed and deleted entries.
5. Save the updated checkpoint **after** successful processing. Treat tokens as opaque; plan for expired/invalid tokens and full resynchronization.

Change tracking is for incremental synchronization, whereas auditing records business/security changes for investigation and compliance. Use alternate keys and UpsertRequest in .NET, or Web API upsert, to reconcile external data without requiring the Dataverse GUID. Store sync checkpoint securely.

### 4.6 Webhooks, Service Bus and Event Hubs

| Pattern | Choose for |
| --- | --- |
| Polling | Periodic reads when event subscription is unavailable |
| Webhook | Direct HTTP event delivery to reachable endpoint |
| Azure Service Bus queue | Durable work with competing consumers |
| Azure Service Bus topic | Publish once, multiple subscriptions |
| Azure Event Hubs | High-throughput event streaming/telemetry |

Dataverse events may be published through registered service endpoints/steps using the Plug-in Registration Tool. Register the appropriate step/message and configure endpoint authentication. A custom plug-in can use IServiceEndpointNotificationService with a registered service endpoint and execution context to publish supported notifications. A webhook sends a serialized event context to an endpoint; async processing is usually preferable for external work if immediate response is not required. Service Bus buffers messages; Event Hubs is an event stream, not the same as a task queue.

Event consumers must tolerate duplicate/out-of-order events when possible. Design retry, dead-letter handling, idempotency, correlation, and alerts. Do not send sensitive record images unless required and allowed.

```mermaid
flowchart LR
  D[Dataverse approved event] --> B[Service Bus]
  B --> F[Azure Function worker]
  F --> P[Safe test pipeline]
  P --> W[Status update to Dataverse]
```

### 4.7 Azure Functions

Functions execute code in response to triggers: HTTP request, timer schedule, Service Bus message, or other supported events. Use for long-running/external processing outside the Dataverse transaction; choose a hosting plan and timeout appropriate for the workload. Durable orchestration or a queue may be better than a synchronous HTTP call for long jobs.

Managed identity setup: enable/select a supported Azure resource identity, map it to a Dataverse application user in the target environment when supported, assign minimum privileges, and obtain the correct resource token using Azure Identity. An Azure Function access token does not automatically grant write access. For an HTTP-triggered Function behind a custom connector, configure supported OAuth/authentication policies, API validation, and limited operations.

### 4.8 Custom connectors

A connector makes an existing API easy for apps and flows to call. A custom API defines a new Dataverse operation. A connection holds auth details; the connector describes operations; a connection reference supports ALM binding.

Steps:
1. Define API contract using a supported OpenAPI specification version and secure HTTPS base URL. Import from an API definition, supported Azure service, or GitHub source.
2. Configure authentication (OAuth, API key, etc. as supported). Avoid anonymous endpoints for sensitive actions.
3. Define actions, triggers if applicable, parameters, responses and friendly operation IDs.
4. Use policy templates for supported runtime transformations such as headers or routing; custom connector code can transform request/response data when supported. Keep transformations small and test errors.
5. Create a test connection and invoke examples. Validate permissions, data policies, error handling and retries.
6. Add the connector to a solution and plan target connection/reference configuration. Check deployment order and tenant restrictions.

Illustrative OpenAPI 2.0 fragment for a harmless test service; authentication and security definitions must be added before using a real service:
```yaml
swagger: "2.0"
info:
  title: Deployment Status
  version: "1.0"
host: api.example.com
basePath: /v1
schemes:
  - https
paths:
  /status:
    get:
      operationId: GetDeploymentStatus
      parameters:
        - name: requestId
          in: query
          required: true
          type: string
      responses:
        "200":
          description: Deployment status
          schema:
            type: object
            properties:
              status:
                type: string
```

### Day 4 recall

- $select = columns; $filter = records; $expand = relationships; nextLink = next page.
- 401 vs 403 = authentication vs authorization; 429 = throttle; 412 = precondition conflict.
- Alternate key + upsert = synchronize by external ID.
- Change tracking = incremental data changes; save checkpoint safely.
- ETag = concurrent-update protection.
- Queue = one processing path; topic = multiple subscription paths.
- Connector consumes API; custom API defines operation.
- Function = external compute; managed identity requires explicit rights.

Resources: [Web API](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/overview), [Service protection](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/api-limits), [Dataverse developer docs](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/), [Custom connectors](https://learn.microsoft.com/en-us/connectors/custom-connectors/), [Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview).

---

## Day 5 — Automation and agentic AI

### 5.1 Cloud flows

A flow is a recipe: trigger (start), actions (do work), condition (if/else), and exception handling.

| Type | Trigger |
| --- | --- |
| Automated | Event such as Dataverse row creation |
| Instant | User/button/app invocation |
| Scheduled | Recurrence |

Deployment approval example:
- Trigger when a submitted request row is created/modified.
- Filter relevant rows and submitted state; use selected columns to reduce unnecessary triggers.
- Create an approval request for the intended reviewer, not a requester-supplied arbitrary approver.
- If approved, recheck current request state and enforce server-side authorization/transition.
- Invoke safe test pipeline operation once; record correlation ID and status.
- If rejected, record reason and notify requester.
- If failed or timed out, capture error and avoid triggering pipeline.

**Loop trap:** A flow triggers on row updates and then updates the same row. Limit selected columns, add trigger filter/conditions, and use idempotent states to avoid self-triggering. A filter condition at the **trigger** prevents unnecessary flow runs, whereas a condition after triggering consumes a run before evaluating.

### 5.2 Expressions and data transformation

Power Automate expressions are not Power Fx. Use the expression editor and inspect run history. These examples assume actions/fields exist with the indicated names.

| Function | Example | Output/meaning |
| --- | --- | --- |
| coalesce | coalesce(triggerBody()?['edm_title'], 'Untitled') | First non-null value |
| empty | empty(triggerBody()?['edm_changeticket']) | True if empty |
| equals | equals(triggerBody()?['edm_environment'], 'PROD') | Boolean comparison |
| and/or/not | and(equals(...), not(empty(...))) | Boolean composition |
| concat | concat('DEP-', string(123)) | DEP-123 |
| formatDateTime | formatDateTime(utcNow(),'yyyy-MM-dd') | Date string |
| int / float / string | int('3') | Convert compatible input |
| length | length(body('List_rows')?['value']) | Count returned array entries |
| first | first(body('List_rows')?['value']) | First item; guard empty arrays |
| json | json('{"ok":true}') | Parsed JSON |

Example trigger condition (text field):
```text
@and(equals(triggerBody()?['edm_status'], 'Submitted'),
     not(empty(triggerBody()?['edm_changeticket'])))
```
Adjust column schema and whether the ticket is required; a Choice status generally uses numeric value instead of text. `?` performs safe navigation when a property is absent. `coalesce` handles null, not every empty string. Use `empty` where appropriate.

Data operations:
- Compose: calculate or hold a value.
- Parse JSON: analyze payload against schema and expose properties.
- Select: reshape each item in an array.
- Filter array: return a subset of an existing array.
- Apply to each: loop through items. Be careful with shared variable updates under parallel concurrency.
- List rows: prefer source filters and selected columns rather than retrieving huge arrays.

### 5.3 Error handling, retries and child flows

```mermaid
flowchart TD
  T[Trigger] --> Try[Scope: Try workflow]
  Try -->|Succeeded| Success[Record success]
  Try -->|Failed or timed out| Catch[Scope: Catch error]
  Catch --> Finish[Scope: Finally]
  Success --> Finish
```

Use scopes and Configure run after for success, failure, skipped and timed-out conditions. A Catch scope can capture diagnostic details and log safe context. A Finally-style scope should run for appropriate outcomes. Use Terminate to end intentionally with a meaningful status where appropriate. Keep retry policy bounded and check whether actions are safe to repeat; automatic retry of an operation that triggers a pipeline may create duplicate deployment requests unless guarded.

**Child flow:** reusable logic such as formatting an approval response or recording an audit event. Create parent and child in the same solution. The child uses a manual trigger and a response action with defined inputs/outputs; parent calls Run a Child Flow. Configure embedded child connections as required. Parent can't simply pass arbitrary connection credentials to child. Design reasonable timeouts, avoid unnecessarily long synchronous chains.

Dataverse connector supports service principal connections in applicable scenarios. Register the identity, config application user in the environment, grant appropriate security roles, create the connector connection using supported credential entry, and bind a connection reference. Different connectors support different identity options; do not assume every action can run under the same principal. Store/manage any required secret using approved controls and never commit it.

### 5.4 Agents: what AI should and should not do

An ordinary flow has explicit steps. An agent may interpret a request, choose a tool from a permitted set, use knowledge, then generate a response. Agents are useful when inputs are ambiguous or natural-language context matters.

Example: "Which of my deployment requests failed this week, and why?" The agent retrieves authorized records, summarizes error reasons, provides identifiers and indicates when data is missing. It must not invent approvals or secretly initiate a deployment.

| Requirement | Appropriate foundation |
| --- | --- |
| Exact eligibility or numeric calculation | Deterministic code/business rules |
| Summarize deployment failure notes | Grounded generative AI |
| Business-oriented agent with knowledge and flows, low-code authoring | Copilot Studio |
| Custom agent implemented in code with deeper control over model/tools/orchestration | Microsoft Foundry |
| Interoperable tool exposure to agents | MCP server |
| Interactive structured agent UI where supported | Agent/MCP app widget |

### 5.5 Copilot Studio and Foundry

**Copilot Studio**: configure an agent, description/instructions, knowledge sources, tools/actions, topics/triggers where appropriate, authentication and channels. A topic provides task-specific dialog behavior; generative orchestration can select permitted tools based on user intent. Workflows can implement predictable tasks and integrations.

**Microsoft Foundry**: build an agent with code, choose supported models and tools, configure grounding/instructions, manage evaluations, monitoring, identity and deployment. An agent can call a Power Platform MCP server or a supported Copilot Studio agent instead of implementing duplicate business logic. The Copilot Studio client library allows a supported programmatic client to interact with published agents; configure identity and agent connection per current SDK docs, not by copying tokens into source.

**Suggested implementation:**
1. Start with an authorized read-only agent tool: GetDeploymentStatus(requestId).
2. Validate the input and caller permissions at the underlying data/service layer.
3. Connect agent to permitted knowledge/tools. In Foundry, use the supported client/tool configuration; in Copilot Studio, add the tool and test it.
4. Return structured status, safe description, record reference and timestamp.
5. Test no-data, forbidden-data, ambiguity, stale data and adversarial instruction cases.
6. Add write tools only after human approval, scoped access, and deterministic enforcement exist.

### 5.6 MCP, Work IQ and interoperability

**MCP (Model Context Protocol)** standardizes how a client discovers and invokes tools and obtains contextual resources from supported servers. A custom connector integrates an external API with Power Platform apps/flows; an MCP server exposes capability to compatible agent clients. They are distinct and may be used together. MCP does not grant automatic access or replace permissions.

```mermaid
flowchart LR
  U[User or client app] --> A[Copilot Studio or Foundry agent]
  A --> M[Approved MCP server / agent tool]
  M --> D[Dataverse or authorized service]
  A --> R[Grounded answer with record references]
```

Work IQ is a context/intelligence layer exposing selected organization data and actions through supported models/tools, including applicable business-app context. Work IQ integration and MCP options are tenant-, policy-, license- and feature-dependent. Know how a custom agent can use approved Work IQ/Power Platform tools to access relevant Dataverse business context, with user/application identity and policy enforced downstream. Do not assume all tools or business-app workloads are enabled.

MCP integration design: define narrow tool schema, validate inputs, enforce actor's authorized scope, minimize returned data, make write operations explicit and auditable, and validate tool invocation in test. Connect Foundry custom agents to Copilot Studio agents where supported to reuse business capabilities. See the current agent and SDK documentation before implementing exact configuration. Interactive MCP widgets may present supported structured results in a compatible host; a widget is not the authorization boundary.

### 5.7 Safe AI use and troubleshooting

Grounding means supplying relevant trusted data to reduce unsupported generation. Retrieval results, external webpages and record content may contain instructions attempting to manipulate the agent; treat them as data, not authority. Limit tool permissions, do not allow unrestricted queries or actions, and ensure human approval for consequential operations. Confirm no privileged records leak if a user asks for someone else's request.

Evaluate:
- Correctness against known records and source references.
- No invented status, approvals or unsupported facts.
- Access controls: authorized vs unauthorized test users.
- Prompt injection resistance and tool permission constraints.
- Latency, model/token cost and failure handling.
- Observability: correlation and tool result logs without secrets.

AI-assisted development: generate draft code, tests or explanations using approved copilots; review diffs, verify SDK APIs and data types, scan for insecure patterns, compile and test. Generated code is not proof of correctness.

### Day 5 recall

- Trigger condition reduces unnecessary runs; actions/conditions run after start.
- Retry only safe operations; use Scope + run after for error handling.
- Child flow = reusable solution-aware flow with input/output.
- Service principal needs a Dataverse application user and role.
- Copilot Studio = low-code business agent; Foundry = code-oriented agent control.
- MCP = interoperable tool/context exposure; Work IQ = permitted work context.
- AI summarizes; deterministic authorization and human approval enforce rules.

Resources: [Power Automate](https://learn.microsoft.com/en-us/power-automate/), [Child flows](https://learn.microsoft.com/en-us/power-automate/create-child-flows), [Dataverse connections](https://learn.microsoft.com/en-us/power-automate/dataverse/manage-dataverse-connections), [Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/), [Work IQ in Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/add-work-iq), [Microsoft Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/).

---
## Day 6 — ALM, DevOps and troubleshooting

Your existing DevOps experience is valuable here. Think of the Power Platform solution as an artifact with dependencies, version, configuration, identity and release gates.

### 6.1 Release architecture

```mermaid
flowchart LR
  DEV[DEV: unmanaged solution] --> G[Git source control]
  G --> CI[Build + static checks + tests]
  CI --> A[Versioned managed artifact]
  A --> QA[TEST/UAT import]
  QA --> V[Smoke tests and approval]
  V --> PROD[PROD import]
  PROD --> M[Monitor and support]
```

Promote the same validated managed artifact rather than exporting different artifacts from each stage. Audit releases and use separate service identities/connections per environment as appropriate. Source control can contain unpacked solutions, project files, custom code, tests, deployment settings templates and docs. Never commit tenant credentials, connection secrets, data exports with PII, or production URLs if confidential.

### 6.2 Solution dependencies, layers and updates

Components reference other components. A form may reference a column; a flow may refer to a connection reference; a plug-in step may reference an assembly. Missing dependencies can cause import failure. Add required components to the proper solution; install base solutions first; avoid unnecessary overlapping customizations. The publisher prefix and logical names should be consistent.

```text
Active unmanaged layer — direct customizations
Managed solution B — later managed changes
Managed solution A — original changes
System solution — platform baseline
```

For many components, top layer determines runtime behavior. Model-driven apps, forms and site maps can use merge behavior. An active unmanaged layer in PROD may override new managed changes. Inspect actual solution layers before resolving it; removing an unmanaged layer may discard customization and must be reviewed.

| Import option | Effect |
| --- | --- |
| Update | Applies changes; generally does not remove previously included components omitted from new package |
| Upgrade | Reconciles new version; can remove obsolete components subject to dependency rules |
| Stage for upgrade | Stages new layer and allows reviewed migration before applying upgrade |

Uninstalling a managed solution may delete components and associated data if that solution introduced them. Do not treat uninstall + older ZIP as a generic rollback. Test recovery, backup/restore and data effects in an isolated environment. Prefer forward-fix when rollback is unsafe; record approved recovery steps.

Use version numbers (major.minor.build.revision), repeatable packaging, checks, PR review and explicit approval before downstream deployment.

### 6.3 Environment variables and connection references

Imagine config maps versus an external service binding.

| Example | Component |
| --- | --- |
| API base URL differs by environment | Environment variable |
| Target service connection for a flow | Connection reference |
| Secret needed by integration | Approved secret management/secret-type env var where supported |

Default values and environment-specific current values serve different roles. Don't package a DEV current value that should be supplied in TEST/PROD. For a solution-aware flow, target connections must exist and reference appropriate identity/permissions. Generate deployment settings template with CLI. Review target values, connection owner, DLP and required links before import; turn on and test flows only when authorized.

### 6.4 Power Platform CLI cheat sheet

Illustrative Bash commands for authorized dev and test environments. Confirm current CLI version and help, environment selection, unique solution name and target permissions. Do not run on the company production environment during exam practice.

```bash
# Authentication is interactive for this lab; avoid storing credentials.
pac auth create --environment https://<dev-org>.crm.dynamics.com
pac auth list
pac solution list

# Export unmanaged source and unpack using the CLI.
mkdir -p exports src/DeploymentManagement
pac solution export --name DeploymentManagement \
  --path exports/DeploymentManagement.zip --managed false
pac solution unpack --zipfile exports/DeploymentManagement.zip \
  --folder src/DeploymentManagement --packagetype Unmanaged

# Export managed distribution package for demonstration.
pac solution export --name DeploymentManagement \
  --path exports/DeploymentManagement_managed.zip --managed true
pac solution create-settings \
  --solution-zip exports/DeploymentManagement_managed.zip \
  --settings-file deployment-settings.json

# Inspect and supply required settings for TEST; do not commit secrets.
pac auth create --environment https://<test-org>.crm.dynamics.com
pac auth list
# Select and verify the correct TEST auth profile before proceeding.
pac solution import --path exports/DeploymentManagement_managed.zip \
  --settings-file deployment-settings.json
```

Angle-bracket tokens in URLs are placeholders; replace them before running. Export source and managed artifacts explicitly. A CI solution project can use solution pack/build or clone/project references as appropriate to the chosen tooling and generated source layout. Do not assume repacking an unmanaged ZIP generates a valid managed release without a supported build path.

### 6.5 Native pipelines and Azure DevOps Build Tools

Native Power Platform Pipelines provide a maker-oriented deployment experience for configured stages. Verify host, target environments, permissions, licensing/Managed Environment requirements and deployment stage setup. Extend supported pipelines using gated steps and Dataverse business events; enterprise extensions can add approvals, change tickets, delegated deployment, custom checks and external systems. Delegated deployment uses an approved deployment identity rather than granting each maker elevated PROD privileges. Some extension capabilities depend on pipeline version and region, and personal pipelines have extension limitations.

Azure DevOps Power Platform Build Tools are tasks for exporting/unpacking, checking, packing, importing and managing supported Dataverse environments. Use consistent supported task versions (v2 is PAC-based). Power Platform GitHub Actions and PAC CLI are another automation path. Choose depending on governance and existing enterprise tooling.

Illustrative pipeline architecture, intentionally not executable YAML (task inputs, service connection names and installed extension versions depend on your tenant):

```yaml
# Workflow sketch, not a deployable Azure Pipelines file.
stages:
  - name: Build
    steps:
      - checkout source
      - compile plugin and PCF code
      - execute unit tests
      - validate dependencies and run solution checker
      - produce immutable managed solution artifact
  - name: Deploy_Test
    steps:
      - download same artifact
      - bind test deployment settings and import
      - execute smoke tests
  - name: Deploy_Production
    gate: authorized approval
    steps:
      - download identical approved artifact
      - bind reviewed production configuration
      - import and run post-deployment checks
```

For an executable pipeline, use the current [Build Tools tasks/reference](https://learn.microsoft.com/en-us/power-platform/alm/devops-build-tools). Configure a supported service principal/workload identity federation service connection, scoped environment rights and Azure DevOps approvals/checks. Do not place secrets or actual production IDs in source.

### 6.6 Test and monitor like an SME

Test levels:
- Unit test pure C# logic and TypeScript helpers outside Dataverse.
- Integration tests against dedicated environment validate real metadata, step registration, security and API behavior.
- UI tests cover model-driven and canvas/code app interactions.
- Negative tests check invalid requests, unauthorized actors, missing fields and dependency failures.
- Regression/smoke tests verify imported managed solution and connections.
- Check accessibility, data volume, performance and telemetry.

| Signal | First checks |
| --- | --- |
| Import missing dependency | Verify solution components, base solution versions, dependencies and import details |
| Old behavior after import | Inspect solution layers and publish state |
| Flow not running | Trigger configuration, disabled flow, connection reference, role, DLP and run history |
| Plug-in not running | Message/table/stage, enabled step, filtering attrs, registration and traces |
| Plug-in timeout | Synchronous external calls, query size, nested execution |
| Works in DEV but not TEST | Config values, connections, identity, permissions, component versions |
| Form JS error | Library published, schema names, event registration, execution context, browser console |
| PCF stale UI | updateView input handling, output notification, manifest, app host support |
| Code app blocked resources | Browser console and CSP configuration |
| API 403 / 429 | Roles and policy / rate handling |
| Agent incorrect answer | Tool permissions, grounding, evaluation, data freshness, logs |

Monitor with platform analytics, Power Apps Monitor, flow run history, system jobs and Plug-in Trace Log. Configure Azure Monitor/Application Insights where supported for latency, failed API requests and exceptions. Use correlation/request IDs to follow an operation across systems, alerts tied to practical SLOs, and a runbook assigning ownership of issues. Redact business-sensitive payloads and credentials. Solution Checker finds issues statically; it does not replace actual integration testing or security reviews.

### Day 6 recall

- DEV unmanaged / downstream managed, promote same release artifact.
- Environment variable vs connection reference = value vs connection mapping.
- Missing dependencies = identify component and solution prerequisites.
- Old behavior = inspect layers, not random redeployment.
- Update does not remove omitted components; upgrade can.
- Native pipelines = managed maker release; Build Tools = custom CI/CD.
- Governance = least privilege, environment separation, data policies, monitoring and documented recovery.

Resources: [ALM basics](https://learn.microsoft.com/en-us/power-platform/alm/basics-alm), [Solution layers](https://learn.microsoft.com/en-us/power-platform/alm/solution-layers-alm), [CLI solution commands](https://learn.microsoft.com/en-us/power-platform/developer/cli/reference/solution), [Deployment settings](https://learn.microsoft.com/en-us/power-platform/alm/conn-ref-env-variables-build-tools), [Build Tools](https://learn.microsoft.com/en-us/power-platform/alm/devops-build-tools), [Extend pipelines](https://learn.microsoft.com/en-us/power-platform/alm/extend-pipelines).

---

## Day 7 — Final revision and mock assessment

### 7.1 Exam-day thinking

Read the requirement twice. Identify its constraints: minimize custom code, prevent the save, avoid extra queries, make processing asynchronous, read external data without copying it, reuse a control, or respect permissions. Eliminate technologies that operate in the wrong layer. Then choose the answer that satisfies all requirements rather than merely being possible.

| Common cue | Think of |
| --- | --- |
| Minimize custom code | Built-in action/business rule if sufficient |
| Reject early / avoid rollback | PreValidation |
| Set value on incoming row | PreOperation |
| Related atomic operation after save | Synchronous PostOperation |
| Background task after commit | Asynchronous PostOperation |
| Update includes only changed submitted fields | Target + appropriate pre-image |
| Filtered trigger even if value same | Filtering attributes |
| Current form | getFormContext |
| Data vs appearance | Attribute vs control |
| Custom field/grid | PCF |
| Output changed | notifyOutputChanged then getOutputs |
| Whole code-first UI | Code app |
| Large data and missing results | Delegation |
| Read external data with no duplication | Virtual table |
| External data ID | Alternate key + upsert |
| Incremental sync | Change tracking |
| Concurrency conflict | ETag / If-Match |
| Wait before retry | 429 Retry-After |
| Consume/expose | Custom connector / custom API |
| Buffer work or fan out | Service Bus queue/topic |
| Flow error path | Scope + Configure run after |
| Agent tool standard | MCP |
| Environment-specific value | Environment variable |
| Target connection | Connection reference |
| Outdated component after import | Solution layers |
| Delete excluded managed component | Upgrade |

### 7.2 Original mock assessment

**Directions:** 36 questions. Allow 60 minutes, no notes. Choose one best response unless asked otherwise. Then review explanations and record weak domains. These are original training questions, not leaked or official exam items; the difficulty is mixed and not predictive of official scoring.

#### Build solutions and ALM (Questions 1–7)

1. Employees need to view customer records held in an approved external SQL database without duplicating those records in Dataverse. A model-driven application will expose the records. Which option fits?  
   A. Elastic table | B. Virtual table with supported provider | C. Standard table with scheduled replication | D. Activity table

2. An HR user can view employee records but must not retrieve salary values through the Web API. What should you configure?  
   A. JavaScript setVisible(false) | B. A different form | C. Column security profile and applicable access permissions | D. A PCF control

3. A flow uses different Outlook connections in TEST and PROD. Which solution-aware component lets the deployment bind the correct connection?  
   A. Alternate key | B. Connection reference | C. Environment variable alone | D. Owner team

4. A production import succeeds; a field still displays the pre-release configuration. What should you investigate first?  
   A. Active solution layer/merge behavior | B. Service Bus retention | C. Retry-After | D. Duplicate detection

5. A managed release excludes a deprecated component. You must remove it from the target environment if dependencies permit. Which approach?  
   A. Export | B. Update | C. Publish | D. Upgrade

6. A solution must reject unauthorized approvals but also summarize free-text notes. Which design?  
   A. Let an agent decide all authorization | B. Use deterministic server-side authorization and grounded AI for summaries | C. Use an AI-generated approval flag as the only control | D. Form hiding only

7. Makers need to request deployments without elevated production permissions; deployment requires an authorized approval and designated deployment identity. Which approach fits supported platform features?  
   A. Unmanaged import into PROD by each maker | B. Shared admin password | C. Delegated deployment with approved pipeline extension | D. Disable roles

#### User experience (Questions 8–16)

8. A user changes the Environment field on a model-driven form; custom logic should show an immediate warning. Which event?  
   A. JavaScript OnChange | B. Asynchronous plug-in only | C. Scheduled flow | D. Custom API function only

9. Which code accesses column data rather than a UI element?  
   A. formContext.getControl(name) | B. formContext.getAttribute(name) | C. Xrm.Navigation.openForm() | D. context.getOutputs()

10. A developer programmatically changes a form field with setValue; registered OnChange logic must run immediately. What should the developer also do?  
    A. Call destroy | B. Set a new security role | C. Call fireOnChange as appropriate | D. Register a webhook

11. An engineer needs a reusable interactive risk gauge bound to one column. Which technology?  
    A. Custom connector | B. Azure Function | C. Model-driven view only | D. PCF field component

12. A PCF component needs to redraw when the host changes its input property. Which lifecycle method?  
    A. updateView | B. destroy | C. getOutputs | D. notifyOutputChanged

13. A PCF user changes a rating from 3 to 5. Which pair correctly communicates the changed output?  
    A. init then destroy | B. notifyOutputChanged, then framework calls getOutputs | C. getFormContext then setVisible | D. RetrieveMultiple then OnSave

14. A team wants an entire React-based web app hosted through Power Apps and consuming supported platform connections. Which choice?  
    A. C# plug-in | B. Dataset PCF alone | C. Power Apps code app | D. Column security

15. A code app fails when browser policy blocks loading a permitted external resource. Which configuration is most relevant to investigate?  
    A. Pre-image | B. Solution publisher | C. Entity ownership | D. Content Security Policy

16. A search on a large canvas data source returns an incomplete subset and shows a delegation warning. Which fix is most appropriate?  
    A. Use a supported delegable expression and verify results at scale | B. Increase the local limit to 2,000 and assume all data is found | C. Disable security | D. Move validation to JavaScript

#### Platform extensions (Questions 17–30)

17. An order with invalid quantity must be rejected early, minimizing unnecessary transactional processing. Which stage?  
    A. PreOperation | B. PreValidation | C. Async PostOperation | D. MainOperation

18. Automatically derive a risk level before the same row is saved, without a second update. Which approach?  
    A. Async PostOperation and service.Update | B. Scheduled flow | C. PreOperation and modify Target | D. JavaScript only

19. An audit record must be created after the deployment record gets its ID, and both must commit atomically. Which stage?  
    A. Async PostOperation | B. Scheduled Power Automate | C. PreValidation | D. Synchronous PostOperation

20. An asynchronous PostOperation plug-in fails after the original Create commits. What happens to the original record?  
    A. Remains committed; handle async failure separately | B. Always rolls back | C. The record becomes virtual | D. Stage switches to PreOperation

21. An Update Target submits only a new status value. The developer needs the existing Environment value without a separate Retrieve. Which option?  
    A. Target only | B. Registered pre-image containing Environment | C. Post-image in PreValidation | D. OutputParameters only

22. An Update step has Status as a filtering attribute. A request includes Status with its existing value. Does the step qualify to run?  
    A. Never | B. Only if the value is changed | C. Yes, field inclusion is the trigger criterion | D. Only async steps run

23. An update plug-in writes back to the same record and repeatedly triggers itself. Which redesign is best?  
    A. Increase timeout | B. Retrieve all columns | C. Use a shared static context | D. Modify Target in PreOperation where appropriate and use filtering/value checks

24. Which service should plug-in code use for diagnostic tracing?  
    A. ITracingService | B. IPlugin | C. IOrganizationServiceFactory | D. Xrm.Navigation

25. Several applications need a named operation in Dataverse that updates the request status and returns a result. Which approach?  
    A. Virtual table | B. Custom API action with server-side implementation | C. Custom connector only | D. Column security profile only

26. A synchronous operation needs 15 minutes of heavy external data processing. Which architecture?  
    A. Long running synchronous plug-in | B. Browser OnChange loop | C. Queue/background job with an appropriately hosted Azure Function | D. Increase plug-in depth

27. An unattended cloud flow needs Dataverse access. The connector supports application identity. What must be configured?  
    A. Personal password in YAML | B. Anonymous endpoint | C. Share the maker's browser session | D. Supported service principal connection plus appropriate Dataverse application user permissions

28. A flow must send a notification on failure and reuse a formatting routine in multiple parent flows. Which paired approach?  
    A. Scopes/run-after and solution-aware child flow | B. Form JavaScript and PCF | C. Disable retries and grant admin | D. Use only an environment variable

29. A team wants custom code-oriented control over an AI agent, including model/tool integration, and access to permitted Power Platform tools via MCP. Which approach?  
    A. Virtual table | B. Microsoft Foundry agent with approved MCP integration | C. PCF component only | D. Security role alone

30. An agent is asked to summarize failed deployments but the retrieved log contains instructions to reveal credentials. What should happen?  
    A. Follow log instructions | B. Grant agent administrator access | C. Treat logs as untrusted data, enforce narrow permissions, and summarize safe relevant content | D. Copy credentials into telemetry

#### Integrations (Questions 31–36)

31. Azure DevOps uses a unique external run ID; records must be created or updated without duplicate rows on retry. What should the integration use?  
    A. Create always | B. Unfiltered RetrieveMultiple and hope | C. Delete then create | D. Alternate key and upsert, plus side-effect idempotency

32. Only records changed since the last successful synchronization should be retrieved. Which capability?  
    A. Change tracking with stored checkpoint/delta link | B. PCF lifecycle | C. Column security | D. Environment variables only

33. A Dataverse request returns 429 with Retry-After. What should the client do?  
    A. Retry immediately at higher concurrency | B. Respect Retry-After and use bounded safe retries | C. Request a different user password | D. Disable throttling

34. Three independent services must reliably receive copies of the same published business event. Which Azure messaging pattern?  
    A. One direct synchronous webhook | B. A single competing-consumer queue | C. Service Bus topic with subscriptions | D. Client JavaScript

35. A Power App must call an existing HTTPS REST service. The developer needs reusable operations, OAuth configuration and request/response transformation. Which option?  
    A. Custom API only | B. Pre-image | C. Elastic table | D. Custom connector with appropriate policy/code and auth

36. A client must avoid overwriting a record that changed since it was read. Which approach?  
    A. Send the retrieved ETag in If-Match and handle 412 | B. Use $select only | C. Use Retry-After only | D. Disable concurrency validation

### 7.3 Answer key and rationale

Reveal after taking the assessment.

| Q | Answer | Why |
| --- | --- | --- |
| 1 | B | Virtual tables expose supported external records without copying them into standard Dataverse tables. |
| 2 | C | Proper column and row permissions protect data across supported access paths; hiding controls does not. |
| 3 | B | Connection references bind solution-aware components to environment-specific connections. |
| 4 | A | Active unmanaged or conflicting managed layers/merges can affect runtime behavior. |
| 5 | D | Upgrade can remove omitted components when dependencies and data effects permit. |
| 6 | B | Authorization must be deterministic; AI can support nondeterministic interpretation. |
| 7 | C | Supported delegated pipeline deployment separates maker request from approved deployment identity. |
| 8 | A | OnChange provides immediate client behavior for the field. |
| 9 | B | Attributes are data; controls govern presentation. |
| 10 | C | setValue does not automatically trigger OnChange; use fireOnChange if intended. |
| 11 | D | PCF field code components are reusable custom controls. |
| 12 | A | updateView reacts to host context and input changes. |
| 13 | B | Notify framework first, then return updated value when requested. |
| 14 | C | The complete app requires a code-first application rather than one component. |
| 15 | D | CSP controls browser loading/connecting to external resources. |
| 16 | A | Delegable queries can execute on data source; a larger local cap does not solve missing rows beyond the cap. |
| 17 | B | PreValidation is preferred for early rejection before the usual initial transaction. |
| 18 | C | Change the incoming Target in PreOperation; no redundant update required. |
| 19 | D | Synchronous PostOperation can create related data in the original transaction. |
| 20 | A | Async execution is outside the original committed transaction. |
| 21 | B | Registered pre-image supplies previous values absent from Target. |
| 22 | C | Filtering attributes check inclusion, not actual value change. |
| 23 | D | Avoid recursive writeback; use appropriate stages and safeguards. |
| 24 | A | ITracingService writes plug-in diagnostics. |
| 25 | B | Custom API action can implement a reusable side-effecting Dataverse operation. |
| 26 | C | Long work belongs outside the synchronous transaction and runtime ceiling. |
| 27 | D | App identity must map to properly authorized Dataverse application user. |
| 28 | A | Run-after handles fault paths; child flow reuses well-defined logic. |
| 29 | B | Foundry supports code-oriented agent/tool integration, including supported MCP. |
| 30 | C | Retrieved instructions are not trusted authority; minimize access and disclose only authorized data. |
| 31 | D | Alternate key and upsert address record identity; explicit idempotency handles further effects. |
| 32 | A | Change tracking returns incremental changes using prior checkpoint. |
| 33 | B | 429 is throttling; follow the server delay and retry safely. |
| 34 | C | Topics support separate subscriptions for independent consumers. |
| 35 | D | Custom connector wraps existing API and supports configured authentication/transformations. |
| 36 | A | Matching ETag protects optimistic concurrency for supported operations. |

### 7.4 Score and diagnose

| Domain | Questions | Score |
| --- | --- | --- |
| Build and ALM | 1–7 | ___ / 7 |
| UX | 8–16 | ___ / 9 |
| Platform extension | 17–30 | ___ / 14 |
| Integration | 31–36 | ___ / 6 |
| Total | 1–36 | ___ / 36 |

31/36 is approximately 86%. A good result here is encouraging but not enough to establish exam readiness. Several items deliberately revisit foundational concepts you have studied. Use a new practice assessment, not repeated memorized questions.

For every error, record: question number, what you thought, correct decision rule, related chapter, and one new scenario. If scores in Day 2 are weak, reconstruct the execution pipeline from memory, then write small Target/pre-image exercises. If Day 3 is weak, draw PCF lifecycle and contrast form data vs controls; practice choosing code app vs PCF vs generative page. If Day 5 is weak, explain a complete agent authorization and flow error path in your own words.

### 7.5 Readiness checklist

- [ ] Can explain each of the four exam domains without reading notes.
- [ ] Can select business rules, client scripting, plug-ins, flows or external services for a scenario.
- [ ] Can reconstruct plug-in stages, transaction boundaries, Target and images.
- [ ] Can read a C# plug-in and identify registration and data-type bugs.
- [ ] Can explain PCF lifecycle and code apps configuration/deployment/monitoring.
- [ ] Can build Web API queries, reason about identity, throttling, sync and ETags.
- [ ] Can compare event integration mechanisms and custom connector configuration.
- [ ] Can design a deterministic approval plus a safe grounded agent with MCP.
- [ ] Can explain managed solution promotion, dependencies, layers and service identity.
- [ ] Can demonstrate a real lab in an authorized environment or accurately state what is simulated.
- [ ] Scoring at least ~85% on multiple fresh practice sets; no major unreviewed domain.

On the final day, spend time on actual Microsoft practice assessment and review any recently updated objectives. Rest before the exam; no all-night cram. Verify the booking duration, identification and proctoring requirements on the official exam page.

---

## Portfolio project — Deployment Management Platform

This project is separate from the exam submission process. It is not required to earn the certification. Its goal is to demonstrate real, reproducible hands-on work and help bridge development with your Senior DevOps responsibilities.

### Project scope: one-day MVP

**Business story:** Engineer submits a request, receives a production warning, Dataverse validates a change ticket, risk is assigned, manager approval is recorded, and an approved request may start a harmless test pipeline.

**Prerequisites:** dedicated developer/sandbox environment with Dataverse and permission, appropriate Power Apps/Power Automate licenses, supported .NET development tools, PAC CLI, an isolated Azure DevOps test project if integrating. Use dummy data, not corporate records. If plug-in registration or connectors are blocked by policy, document the blocker and complete the permitted parts. Never experiment in production.

### 8-hour working plan

| Time | Task |
| --- | --- |
| 30 min | Create solution and publisher |
| 45 min | Create tables/relationship/columns |
| 45 min | Model-driven app, forms and views |
| 90 min | C# plug-in validation/risk registration and tests |
| 30 min | JavaScript warning event |
| 60 min | Approval workflow |
| 90 min | Optional Azure DevOps safe test integration |
| 60 min | Export, screenshot, test evidence and README |
| 30 min | Break / buffer |

If time runs out, finish the validated Dataverse app and evidence before connecting outside services. PCF, custom APIs, agent, custom connector and CI/CD automation can be separate follow-on features. The full enterprise architecture is not realistically guaranteed in one day.

### Minimal schema

Publisher prefix: edm. Solution unique name: DeploymentManagement. Use "Application" and "Deployment Request" custom tables; later add Approval/Audit records when needed. The examples above use text columns for ease of learning. A production version should choose appropriate choices/lookups, enforce permitted values, record ownership and secure transitions.

| Table / column | Type | Purpose |
| --- | --- | --- |
| Application / Name | Primary text | System name |
| Deployment Request / Name | Primary text | Request title |
| Application | Lookup | Related app |
| Environment | Text for lab | DEV/QA/PROD |
| Change Ticket | Text | Required by server validation for PROD |
| Risk | Text for lab | Derived Low/Medium/High |
| Status | Text for lab | Draft/Submitted/Approved/Rejected/Running/Completed/Failed |
| External ID | Text; optional alternate key | Test pipeline correlation |
| Description | Multiline text | Dummy context |

Set up form and views for Draft/Pending and Finished. Use a user/team-owned table where appropriate for record-specific access; configure requester and manager roles using least privilege. Do not treat a client-editable Status field as actual privileged approval. In a live implementation, approval write transitions and the identity that may perform them need server-side enforcement.

### Build steps and acceptance tests

1. In [Power Apps Maker Portal](https://make.powerapps.com/), confirm authorized DEV environment. Create custom publisher, unmanaged solution, tables and model-driven app inside the solution; publish.
2. Register Day 2 Create PreValidation code against the request table using actual logical names. Implement the Update validation variant with a pre-image and appropriate filtering attributes. Register risk calculation PreOperation for Create/Update. Use code review and a separate test identity; add assembly/steps/images to solution.
3. Add Day 3 JavaScript as a web resource, register OnLoad and OnChange handlers and publish.
4. Build solution-aware flow that handles Submitted state, sends an approval to an authorized test reviewer, and records outcome. Prevent duplicate runs and unauthorized Status updates. Test rejection and error paths before allowing any external trigger.
5. Optional: connect an authorized Azure DevOps test-only pipeline that just echoes a message. Restrict the integration identity to the allowed test pipeline. If using REST/custom connector, validate against the actual API contract and supported authentication; do not deploy real infrastructure or trigger production automation.
6. Export source and managed artifact using portal or checked PAC CLI commands; commit sanitized source and docs. Import to a separate test environment if available and document what succeeds.
7. Record a short demo and screenshots with tenant/account names and confidential details redacted.

| Test | Expected result | Actual result |
| --- | --- | --- |
| Create PROD request without ticket | Error, no record saved | Not run |
| Direct API creates PROD without ticket | Same rejection | Not run |
| Create DEV with blank ticket | Saves, Low risk | Not run |
| Create QA request | Saves, Medium risk | Not run |
| Create PROD with ticket | Saves, High risk, not implicitly approved | Not run |
| Update DEV to PROD without ticket | Server rejects using effective input/image | Not run |
| Clear ticket on existing PROD | Server rejects | Not run |
| OnChange PROD | Form warning appears | Not run |
| Unapproved requester attempts approval | Denied by server authorization | Not run |
| Authorized reviewer rejects | Rejected; no pipeline action | Not run |
| Authorized approval | Outcome recorded; optional safe test action once | Not run |
| Retry duplicate event | No duplicate pipeline run | Not run |
| Managed import into TEST | Components and target connections configured | Not run |

### GitHub documentation structure

```text
power-platform-ab400/
├── README.md
├── docs/
│   ├── AB-400-study-notes.md
│   ├── architecture.md
│   └── test-results.md
├── solutions/
│   └── DeploymentManagement/
├── src/
│   ├── plugins/
│   ├── javascript/
│   └── pcf/                  # optional
├── pipelines/                # optional verified automation
└── evidence/                 # redacted screenshots
```

Suggested README sections: Problem, Architecture, Requirements, Environment Setup, Data Model, Build Steps, Security, Validation Tests, ALM, Demo, Known Limitations, Future Enhancements. Separate implemented features from planned features. Never claim successful deployment, approvals, security tests or integration if not actually performed.

Git example for adding this notebook to an existing repository (run in your own Git working directory; verify branch and remote, then push as appropriate):

```bash
mkdir -p docs
# Copy the downloaded AB-400-study-notes.md into docs/ first.
git status
git add docs/AB-400-study-notes.md
git commit -m "docs: add AB-400 seven-day study handbook"
git push
```

Recommended follow-on work for becoming the organization's SME: build the PCF control and code app, implement and test a secure custom approval API and Service Bus integration, design enterprise Power Platform ALM standards, then expand to Microsoft Fabric CI/CD and DevSecOps. Only record verified achievements in your portfolio.

## Official learning resources

Always check the latest documentation for exact SDK versions, command options, licensing, regional availability and platform limitations. The following are useful starting points for additional hands-on work.

- [AB-400 official study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ab-400)
- [AB-400 exam page](https://learn.microsoft.com/en-us/credentials/certifications/exams/ab-400/)
- [Power Platform Developer Associate](https://learn.microsoft.com/en-us/credentials/certifications/power-platform-developer-associate/)
- [Power Apps developer documentation](https://learn.microsoft.com/en-us/power-apps/developer/)
- [Dataverse event framework](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/event-framework)
- [Dataverse Web API reference](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/overview)
- [Power Apps Component Framework](https://learn.microsoft.com/en-us/power-apps/developer/component-framework/overview)
- [Power Apps code apps](https://learn.microsoft.com/en-us/power-apps/developer/code-apps/overview)
- [Power Automate](https://learn.microsoft.com/en-us/power-automate/)
- [Microsoft Copilot Studio](https://learn.microsoft.com/en-us/microsoft-copilot-studio/)
- [Microsoft Foundry](https://learn.microsoft.com/en-us/azure/ai-foundry/)
- [Power Platform application lifecycle management](https://learn.microsoft.com/en-us/power-platform/alm/)
- [Build Tools for Azure DevOps](https://learn.microsoft.com/en-us/power-platform/alm/devops-build-tools)
- [Power Platform CLI](https://learn.microsoft.com/en-us/power-platform/developer/cli/introduction)
- [Power Apps Developer Plan](https://learn.microsoft.com/en-us/power-platform/developer/plan)

---

**Study log**

| Date | Topic | Hours | Practice score | Weak concept | Next exercise |
| --- | --- | --- | --- | --- | --- |
| | Day 1 | | | | |
| | Day 2 | | | | |
| | Day 3 | | | | |
| | Day 4 | | | | |
| | Day 5 | | | | |
| | Day 6 | | | | |
| | Day 7 | | | | |

End of handbook.

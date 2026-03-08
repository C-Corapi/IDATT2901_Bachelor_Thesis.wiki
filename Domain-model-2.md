```mermaid
classDiagram
  direction TB

  class ExtractionType {
    <<enum>>
    Activity
    Task
    Epic
    Decision
    Deliverable
  }

  class PromptContract {
    +type: ExtractionType
    +system_prompt: str
    +rules: "Return valid JSON only"
    +rules: "unknown for missing fields"
  }

  class OutputSchema {
    +topLevelKey: str  %% activities/tasks/epics/decisions/deliverables
    +jsonShape: str
  }

  class LLMRawResponse {
    +content: str  %% JSON string
  }

  class ActivitySchema {
    +title: str
    +description: str
    +owner: str
    +related_deliverables: str
    +confidence: 0..1
    +status: Open|In Progress|Closed
    +source_excerpt: str
  }

  class TaskSchema {
    +title: str
    +description: str
    +owner: str
    +confidence: 0..1
    +status: Open|In Progress|Closed
    +source_excerpt: str
  }

  class EpicSchema {
    +title: str
    +description: str
    +owner: str
    +stakeholder: str
    +scope: str  %% "global/local" per prompt text
  }

  class DecisionSchema {
    +title: str
    +description: str
    +alternatives: str
    +nature: str
    +reach: str
    +deadline: str
    +owner: str
  }

  class DeliverableSchema {
    +requirements: str
    +specifications: str
    +properties: str
  }

  PromptContract --> OutputSchema : defines
  OutputSchema --> LLMRawResponse : expected format

  OutputSchema --> ActivitySchema : when topLevelKey="activities"
  OutputSchema --> TaskSchema : when topLevelKey="tasks"
  OutputSchema --> EpicSchema : when topLevelKey="epics"
  OutputSchema --> DecisionSchema : when topLevelKey="decisions"
  OutputSchema --> DeliverableSchema : when topLevelKey="deliverables"
```
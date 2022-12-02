# Requirements Engineering

Brief description how we handle Requirements Engineering process in our company.

## Activities

The core actions is described as Activities

Outcome of an activity should be one or more work products

### Analyze new problem -> High level project analysis
* Project Manager will go through known issues and new problems.
* Will setup a meeting with stakeholders and go through known requirements.
  * Project Manager (R), CEO (A)
  * Work product: [Vision.docx](https://github.com/smidlma/swi-sdlc/files/10142532/Vision.docx)

### Design the product -> Use case diagrams
* Based on High level analysis and stakeholders needs, Design of the product will be created. It will consist use case diagrams for requirements. Project manager will be consultant for Software architect.
  * Project Manager (C, A), Software Architect (R)
  * Work products are describe here: [Product design](https://github.com/smidlma/swi-sdlc/wiki/Product-design-diagrams#product-design-diagrams)

### Present outcome to stakeholders -> Agreement on basics requirements and start changes
* Project manager and Software architect will setup a meeting with stakeholders and discuss the outcome of Design of the product document.
* They will agree at start requirements and start changes in the requirements and accept the terms on both sides.
  * Project manager (R), Software Architect (C), CEO (A)
  * Work product: [Requirements Specification](https://github.com/smidlma/swi-sdlc/files/10142724/Requirements_tracking.xlsx)

![image](https://user-images.githubusercontent.com/58640322/205339734-1b939a0d-bc4a-4335-a0af-810ce5b0659b.png)


### Create Product backlog -> Product backlog in Jira
* Convert the outcome to product backlog
  * Project manager (R)
  * Work product: Jira Backlog

![image](https://user-images.githubusercontent.com/58640322/205340171-5f1b36ef-cbce-45eb-9558-b8202af97ff6.png)


## Constrains for the tasks example
The Object Constraint Language (OCL) is a [declarative language](https://en.wikipedia.org/wiki/Declarative_language) describing rules applying to [Unified Modeling Language](https://en.wikipedia.org/wiki/Unified_Modeling_Language) (UML)


<img width="720" src="https://user-images.githubusercontent.com/58640322/205349365-ba054d54-8706-44bf-8cc7-6197317e9dd9.png"/>

```python
context: User
inv: User::AllInstances()->isUnique(email)
```

```python
context PipelineManager
def getAllRunningPipelinesTransferedInfo : List<Pipeline> = self.pipelines.get(p|p.isRunning()).collect(transferedData)
```

```python
context Pipeline::runPipeline() post: self.runnedRounds=self.runnedRounds@pre+1
```
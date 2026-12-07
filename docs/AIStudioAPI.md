# AIStudioAPI

All URIs are relative to *https://api.mypurecloud.com*

| Method | Description |
| ------------- | ------------- |
| [**deleteAgenticVirtualagentJobs**](AIStudioAPI#deleteAgenticVirtualagentJobs) | Start the deletion of a virtualAgent. |
| [**deleteConversationsEmailsSummariesSetting**](AIStudioAPI#deleteConversationsEmailsSummariesSetting) | Delete an email summary setting. |
| [**deleteConversationsSummariesSetting**](AIStudioAPI#deleteConversationsSummariesSetting) | Delete a summary setting. |
| [**deleteGuideJobs**](AIStudioAPI#deleteGuideJobs) | Start the deletion of a guide. |
| [**getAgenticVirtualagent**](AIStudioAPI#getAgenticVirtualagent) | Get virtual agent. |
| [**getAgenticVirtualagentJob**](AIStudioAPI#getAgenticVirtualagentJob) | Get a virtualAgent job. |
| [**getAgenticVirtualagents**](AIStudioAPI#getAgenticVirtualagents) | Get all virtual agents. |
| [**getConversationsAllSummariesSettings**](AIStudioAPI#getConversationsAllSummariesSettings) | Get all email and live summary settings. |
| [**getConversationsEmailsSummariesSetting**](AIStudioAPI#getConversationsEmailsSummariesSetting) | Retrieve an email summary setting. |
| [**getConversationsEmailsSummariesSettings**](AIStudioAPI#getConversationsEmailsSummariesSettings) | Get all email summary settings. |
| [**getConversationsSummariesSetting**](AIStudioAPI#getConversationsSummariesSetting) | Receive a summary setting. |
| [**getConversationsSummariesSettings**](AIStudioAPI#getConversationsSummariesSettings) | Get all summary settings. |
| [**getGuide**](AIStudioAPI#getGuide) | Get guide. |
| [**getGuideJob**](AIStudioAPI#getGuideJob) | Get the specified guide deletion job. |
| [**getGuideVersion**](AIStudioAPI#getGuideVersion) | Get a guide version. |
| [**getGuideVersionJob**](AIStudioAPI#getGuideVersionJob) | Get the status of the publishing job for this guide version. |
| [**getGuides**](AIStudioAPI#getGuides) | Get all guides. |
| [**getGuidesJob**](AIStudioAPI#getGuidesJob) | Get the status of the guide content generation job. |
| [**getGuidesTranscriptsDiscoverySnapshotId**](AIStudioAPI#getGuidesTranscriptsDiscoverySnapshotId) | Get the status of a discovery snapshot. |
| [**getGuidesTranscriptsSnapshotGenerate**](AIStudioAPI#getGuidesTranscriptsSnapshotGenerate) | Get the status of a guide generation job. |
| [**patchAgenticVirtualagent**](AIStudioAPI#patchAgenticVirtualagent) | Update a virtual agent. |
| [**patchGuide**](AIStudioAPI#patchGuide) | Update a guide. |
| [**patchGuideVersion**](AIStudioAPI#patchGuideVersion) | Update a guide version. |
| [**postAgenticVirtualagentVersionJobs**](AIStudioAPI#postAgenticVirtualagentVersionJobs) | Start the publishing of a virtual agent version. |
| [**postAgenticVirtualagents**](AIStudioAPI#postAgenticVirtualagents) | Create a virtual agent. |
| [**postConversationsEmailsSummariesPreview**](AIStudioAPI#postConversationsEmailsSummariesPreview) | Trigger summary preview event generation. |
| [**postConversationsEmailsSummariesSettings**](AIStudioAPI#postConversationsEmailsSummariesSettings) | Create an email summary setting. |
| [**postConversationsSummariesPreview**](AIStudioAPI#postConversationsSummariesPreview) | Trigger summary preview event generation. |
| [**postConversationsSummariesSettings**](AIStudioAPI#postConversationsSummariesSettings) | Create a summary setting. |
| [**postGuideSessionTurns**](AIStudioAPI#postGuideSessionTurns) | Add a turn to a guide session. |
| [**postGuideVersionJobs**](AIStudioAPI#postGuideVersionJobs) | Start the publishing of a guide version. |
| [**postGuideVersions**](AIStudioAPI#postGuideVersions) | Create a guide version. |
| [**postGuides**](AIStudioAPI#postGuides) | Create a guide. |
| [**postGuidesJobs**](AIStudioAPI#postGuidesJobs) | Start a guide content generation job. |
| [**postGuidesTranscriptsDiscovery**](AIStudioAPI#postGuidesTranscriptsDiscovery) | Create a discovery job. |
| [**postGuidesTranscriptsSnapshotGenerate**](AIStudioAPI#postGuidesTranscriptsSnapshotGenerate) | Create a guide generation job. |
| [**postGuidesUploads**](AIStudioAPI#postGuidesUploads) | Generate presigned URL for uploading a file content to generate guide |
| [**putConversationsEmailsSummariesSetting**](AIStudioAPI#putConversationsEmailsSummariesSetting) | Update an email summary setting. |
| [**putConversationsSummariesSetting**](AIStudioAPI#putConversationsSummariesSetting) | Update a summary setting. |
{: class="table-striped"}


## deleteAgenticVirtualagentJobs



> [AgenticVirtualAgentJob](AgenticVirtualAgentJob) deleteAgenticVirtualagentJobs(virtualAgentId)

Start the deletion of a virtualAgent.



Wraps DELETE /api/v2/agentic/virtualagents/{virtualAgentId}/jobs  

Requires ALL permissions: 

* agentic:virtualAgentJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let virtualAgentId: String = "" // Virtual Agent ID

// Code example
AIStudioAPI.deleteAgenticVirtualagentJobs(virtualAgentId: virtualAgentId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.deleteAgenticVirtualagentJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualAgentId** | **String**| Virtual Agent ID | |


### Return type

[**AgenticVirtualAgentJob**](AgenticVirtualAgentJob)


## deleteConversationsEmailsSummariesSetting



> Void deleteConversationsEmailsSummariesSetting(summarySettingId)

Delete an email summary setting.



Wraps DELETE /api/v2/conversations/emails/summaries/settings/{summarySettingId}  

Requires ALL permissions: 

* aiStudio:summaryConfig:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let summarySettingId: String = "" // Summary setting id

// Code example
AIStudioAPI.deleteConversationsEmailsSummariesSetting(summarySettingId: summarySettingId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("AIStudioAPI.deleteConversationsEmailsSummariesSetting was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **summarySettingId** | **String**| Summary setting id | |


### Return type

`nil` (empty response body)


## deleteConversationsSummariesSetting



> Void deleteConversationsSummariesSetting(summarySettingId)

Delete a summary setting.



Wraps DELETE /api/v2/conversations/summaries/settings/{summarySettingId}  

Requires ALL permissions: 

* aiStudio:summaryConfig:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let summarySettingId: String = "" // Summary setting id

// Code example
AIStudioAPI.deleteConversationsSummariesSetting(summarySettingId: summarySettingId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("AIStudioAPI.deleteConversationsSummariesSetting was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **summarySettingId** | **String**| Summary setting id | |


### Return type

`nil` (empty response body)


## deleteGuideJobs



> [GuideJob](GuideJob) deleteGuideJobs(guideId)

Start the deletion of a guide.



Wraps DELETE /api/v2/guides/{guideId}/jobs  

Requires ALL permissions: 

* aiStudio:guideJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let guideId: String = "" // Guide ID

// Code example
AIStudioAPI.deleteGuideJobs(guideId: guideId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.deleteGuideJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **guideId** | **String**| Guide ID | |


### Return type

[**GuideJob**](GuideJob)


## getAgenticVirtualagent



> [AgenticVirtualAgent](AgenticVirtualAgent) getAgenticVirtualagent(virtualAgentId)

Get virtual agent.



Wraps GET /api/v2/agentic/virtualagents/{virtualAgentId}  

Requires ALL permissions: 

* agentic:virtualAgent:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let virtualAgentId: String = "" // Virtual Agent ID

// Code example
AIStudioAPI.getAgenticVirtualagent(virtualAgentId: virtualAgentId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getAgenticVirtualagent was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualAgentId** | **String**| Virtual Agent ID | |


### Return type

[**AgenticVirtualAgent**](AgenticVirtualAgent)


## getAgenticVirtualagentJob



> [AgenticVirtualAgentJob](AgenticVirtualAgentJob) getAgenticVirtualagentJob(virtualAgentId, jobId)

Get a virtualAgent job.



Wraps GET /api/v2/agentic/virtualagents/{virtualAgentId}/jobs/{jobId}  

Requires ALL permissions: 

* agentic:virtualAgentJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let virtualAgentId: String = "" // Virtual Agent ID
let jobId: String = "" // jobId

// Code example
AIStudioAPI.getAgenticVirtualagentJob(virtualAgentId: virtualAgentId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getAgenticVirtualagentJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualAgentId** | **String**| Virtual Agent ID | |
| **jobId** | **String**| jobId | |


### Return type

[**AgenticVirtualAgentJob**](AgenticVirtualAgentJob)


## getAgenticVirtualagents



> [AgenticVirtualAgentEntityListing](AgenticVirtualAgentEntityListing) getAgenticVirtualagents(name, nameContains, status, sortBy, sortOrder, pageNumber, pageSize)

Get all virtual agents.



Wraps GET /api/v2/agentic/virtualagents  

Requires ALL permissions: 

* agentic:virtualAgent:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let name: String = "" // Filter by matching name - case insensitive.
let nameContains: String = "" // Filter by name contains - case insensitive.
let status: AIStudioAPI.Status_getAgenticVirtualagents = AIStudioAPI.Status_getAgenticVirtualagents.enummember // Filter by status.
let sortBy: AIStudioAPI.SortBy_getAgenticVirtualagents = AIStudioAPI.SortBy_getAgenticVirtualagents.enummember // Sort by. Default value dateModified.
let sortOrder: AIStudioAPI.SortOrder_getAgenticVirtualagents = AIStudioAPI.SortOrder_getAgenticVirtualagents.enummember // Sort Order. Default value desc.
let pageNumber: Int = 0 // Page number.
let pageSize: Int = 0 // Page size. The maximum page size is 100.

// Code example
AIStudioAPI.getAgenticVirtualagents(name: name, nameContains: nameContains, status: status, sortBy: sortBy, sortOrder: sortOrder, pageNumber: pageNumber, pageSize: pageSize) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getAgenticVirtualagents was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **name** | **String**| Filter by matching name - case insensitive. | [optional] |
| **nameContains** | **String**| Filter by name contains - case insensitive. | [optional] |
| **status** | **String**| Filter by status. | [optional]<br />**Values**: draft ("Draft"), published ("Published") |
| **sortBy** | **String**| Sort by. Default value dateModified. | [optional]<br />**Values**: datemodified ("dateModified"), name ("name"), status ("status") |
| **sortOrder** | **String**| Sort Order. Default value desc. | [optional]<br />**Values**: asc ("asc"), desc ("desc") |
| **pageNumber** | **Int**| Page number. | [optional] |
| **pageSize** | **Int**| Page size. The maximum page size is 100. | [optional] |


### Return type

[**AgenticVirtualAgentEntityListing**](AgenticVirtualAgentEntityListing)


## getConversationsAllSummariesSettings



> [SummarySettingsList](SummarySettingsList) getConversationsAllSummariesSettings(pageNumber, pageSize, name, sortOrder, sortBy)

Get all email and live summary settings.



Wraps GET /api/v2/conversations/all/summaries/settings  

Requires ALL permissions: 

* aiStudio:summaryConfig:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageNumber: Int = 0 // Page number.
let pageSize: Int = 0 // Page size. The maximum page size is 100.
let name: String = "" // Filter by partially matching name - case insensitive.
let sortOrder: AIStudioAPI.SortOrder_getConversationsAllSummariesSettings = AIStudioAPI.SortOrder_getConversationsAllSummariesSettings.enummember // Sort Order. Default value desc.
let sortBy: AIStudioAPI.SortBy_getConversationsAllSummariesSettings = AIStudioAPI.SortBy_getConversationsAllSummariesSettings.enummember // Sort by. Default value dateModified.

// Code example
AIStudioAPI.getConversationsAllSummariesSettings(pageNumber: pageNumber, pageSize: pageSize, name: name, sortOrder: sortOrder, sortBy: sortBy) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getConversationsAllSummariesSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageNumber** | **Int**| Page number. | [optional] |
| **pageSize** | **Int**| Page size. The maximum page size is 100. | [optional] |
| **name** | **String**| Filter by partially matching name - case insensitive. | [optional] |
| **sortOrder** | **String**| Sort Order. Default value desc. | [optional]<br />**Values**: asc ("asc"), desc ("desc") |
| **sortBy** | **String**| Sort by. Default value dateModified. | [optional]<br />**Values**: datemodified ("dateModified"), name ("name"), interactiontype ("interactionType") |


### Return type

[**SummarySettingsList**](SummarySettingsList)


## getConversationsEmailsSummariesSetting



> [EmailSummarySetting](EmailSummarySetting) getConversationsEmailsSummariesSetting(summarySettingId)

Retrieve an email summary setting.



Wraps GET /api/v2/conversations/emails/summaries/settings/{summarySettingId}  

Requires ALL permissions: 

* aiStudio:summaryConfig:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let summarySettingId: String = "" // Summary setting id

// Code example
AIStudioAPI.getConversationsEmailsSummariesSetting(summarySettingId: summarySettingId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getConversationsEmailsSummariesSetting was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **summarySettingId** | **String**| Summary setting id | |


### Return type

[**EmailSummarySetting**](EmailSummarySetting)


## getConversationsEmailsSummariesSettings



> [EmailSummarySettingEntityListing](EmailSummarySettingEntityListing) getConversationsEmailsSummariesSettings(pageNumber, pageSize, name, sortOrder, language, sortBy)

Get all email summary settings.



Wraps GET /api/v2/conversations/emails/summaries/settings  

Requires ALL permissions: 

* aiStudio:summaryConfig:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageNumber: Int = 0 // Page number.
let pageSize: Int = 0 // Page size. The maximum page size is 100.
let name: String = "" // Filter by partially matching name - case insensitive.
let sortOrder: AIStudioAPI.SortOrder_getConversationsEmailsSummariesSettings = AIStudioAPI.SortOrder_getConversationsEmailsSummariesSettings.enummember // Sort Order. Default value desc.
let language: String = "" // Filter by matching language - case insensitive.
let sortBy: AIStudioAPI.SortBy_getConversationsEmailsSummariesSettings = AIStudioAPI.SortBy_getConversationsEmailsSummariesSettings.enummember // Sort by. Default value dateModified.

// Code example
AIStudioAPI.getConversationsEmailsSummariesSettings(pageNumber: pageNumber, pageSize: pageSize, name: name, sortOrder: sortOrder, language: language, sortBy: sortBy) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getConversationsEmailsSummariesSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageNumber** | **Int**| Page number. | [optional] |
| **pageSize** | **Int**| Page size. The maximum page size is 100. | [optional] |
| **name** | **String**| Filter by partially matching name - case insensitive. | [optional] |
| **sortOrder** | **String**| Sort Order. Default value desc. | [optional]<br />**Values**: asc ("asc"), desc ("desc") |
| **language** | **String**| Filter by matching language - case insensitive. | [optional] |
| **sortBy** | **String**| Sort by. Default value dateModified. | [optional]<br />**Values**: datemodified ("dateModified"), name ("name") |


### Return type

[**EmailSummarySettingEntityListing**](EmailSummarySettingEntityListing)


## getConversationsSummariesSetting



> [SummarySetting](SummarySetting) getConversationsSummariesSetting(summarySettingId)

Receive a summary setting.



Wraps GET /api/v2/conversations/summaries/settings/{summarySettingId}  

Requires ALL permissions: 

* aiStudio:summaryConfig:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let summarySettingId: String = "" // Summary setting id

// Code example
AIStudioAPI.getConversationsSummariesSetting(summarySettingId: summarySettingId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getConversationsSummariesSetting was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **summarySettingId** | **String**| Summary setting id | |


### Return type

[**SummarySetting**](SummarySetting)


## getConversationsSummariesSettings



> [SummarySettingEntityListing](SummarySettingEntityListing) getConversationsSummariesSettings(pageNumber, pageSize, name, sortOrder, language, sortBy)

Get all summary settings.



Wraps GET /api/v2/conversations/summaries/settings  

Requires ALL permissions: 

* aiStudio:summaryConfig:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageNumber: Int = 0 // Page number.
let pageSize: Int = 0 // Page size. The maximum page size is 100.
let name: String = "" // Filter by partially matching name - case insensitive.
let sortOrder: AIStudioAPI.SortOrder_getConversationsSummariesSettings = AIStudioAPI.SortOrder_getConversationsSummariesSettings.enummember // Sort Order. Default value desc.
let language: String = "" // Filter by matching language - case insensitive.
let sortBy: AIStudioAPI.SortBy_getConversationsSummariesSettings = AIStudioAPI.SortBy_getConversationsSummariesSettings.enummember // Sort by. Default value dateModified.

// Code example
AIStudioAPI.getConversationsSummariesSettings(pageNumber: pageNumber, pageSize: pageSize, name: name, sortOrder: sortOrder, language: language, sortBy: sortBy) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getConversationsSummariesSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageNumber** | **Int**| Page number. | [optional] |
| **pageSize** | **Int**| Page size. The maximum page size is 100. | [optional] |
| **name** | **String**| Filter by partially matching name - case insensitive. | [optional] |
| **sortOrder** | **String**| Sort Order. Default value desc. | [optional]<br />**Values**: asc ("asc"), desc ("desc") |
| **language** | **String**| Filter by matching language - case insensitive. | [optional] |
| **sortBy** | **String**| Sort by. Default value dateModified. | [optional]<br />**Values**: datemodified ("dateModified"), name ("name") |


### Return type

[**SummarySettingEntityListing**](SummarySettingEntityListing)


## getGuide



> [Guide](Guide) getGuide(guideId)

Get guide.



Wraps GET /api/v2/guides/{guideId}  

Requires ALL permissions: 

* aiStudio:guide:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let guideId: String = "" // Guide ID

// Code example
AIStudioAPI.getGuide(guideId: guideId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getGuide was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **guideId** | **String**| Guide ID | |


### Return type

[**Guide**](Guide)


## getGuideJob



> [GuideJob](GuideJob) getGuideJob(guideId, jobId)

Get the specified guide deletion job.



Wraps GET /api/v2/guides/{guideId}/jobs/{jobId}  

Requires ALL permissions: 

* aiStudio:guideJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let guideId: String = "" // Guide ID
let jobId: String = "" // jobId

// Code example
AIStudioAPI.getGuideJob(guideId: guideId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getGuideJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **guideId** | **String**| Guide ID | |
| **jobId** | **String**| jobId | |


### Return type

[**GuideJob**](GuideJob)


## getGuideVersion



> [GuideVersion](GuideVersion) getGuideVersion(guideId, versionId)

Get a guide version.



Wraps GET /api/v2/guides/{guideId}/versions/{versionId}  

Requires ALL permissions: 

* aiStudio:guideVersion:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let guideId: String = "" // Guide ID
let versionId: String = "" // Version ID

// Code example
AIStudioAPI.getGuideVersion(guideId: guideId, versionId: versionId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getGuideVersion was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **guideId** | **String**| Guide ID | |
| **versionId** | **String**| Version ID | |


### Return type

[**GuideVersion**](GuideVersion)


## getGuideVersionJob



> [GuideVersionPublishJob](GuideVersionPublishJob) getGuideVersionJob(guideId, versionId, jobId)

Get the status of the publishing job for this guide version.



Wraps GET /api/v2/guides/{guideId}/versions/{versionId}/jobs/{jobId}  

Requires ALL permissions: 

* aiStudio:guideVersionJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let guideId: String = "" // Guide ID
let versionId: String = "" // Version ID
let jobId: String = "" // jobId

// Code example
AIStudioAPI.getGuideVersionJob(guideId: guideId, versionId: versionId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getGuideVersionJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **guideId** | **String**| Guide ID | |
| **versionId** | **String**| Version ID | |
| **jobId** | **String**| jobId | |


### Return type

[**GuideVersionPublishJob**](GuideVersionPublishJob)


## getGuides



> [GuideEntityListing](GuideEntityListing) getGuides(name, nameContains, status, sortBy, sortOrder, pageNumber, pageSize)

Get all guides.



Wraps GET /api/v2/guides  

Requires ALL permissions: 

* aiStudio:guide:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let name: String = "" // Filter by matching name - case insensitive.
let nameContains: String = "" // Filter by name contains - case insensitive.
let status: AIStudioAPI.Status_getGuides = AIStudioAPI.Status_getGuides.enummember // Filter by status.
let sortBy: AIStudioAPI.SortBy_getGuides = AIStudioAPI.SortBy_getGuides.enummember // Sort by. Default value dateModified.
let sortOrder: AIStudioAPI.SortOrder_getGuides = AIStudioAPI.SortOrder_getGuides.enummember // Sort Order. Default value desc.
let pageNumber: Int = 0 // Page number.
let pageSize: Int = 0 // Page size. The maximum page size is 100.

// Code example
AIStudioAPI.getGuides(name: name, nameContains: nameContains, status: status, sortBy: sortBy, sortOrder: sortOrder, pageNumber: pageNumber, pageSize: pageSize) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getGuides was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **name** | **String**| Filter by matching name - case insensitive. | [optional] |
| **nameContains** | **String**| Filter by name contains - case insensitive. | [optional] |
| **status** | **String**| Filter by status. | [optional]<br />**Values**: published ("Published"), draft ("Draft") |
| **sortBy** | **String**| Sort by. Default value dateModified. | [optional]<br />**Values**: datemodified ("dateModified"), name ("name"), status ("status") |
| **sortOrder** | **String**| Sort Order. Default value desc. | [optional]<br />**Values**: asc ("asc"), desc ("desc") |
| **pageNumber** | **Int**| Page number. | [optional] |
| **pageSize** | **Int**| Page size. The maximum page size is 100. | [optional] |


### Return type

[**GuideEntityListing**](GuideEntityListing)


## getGuidesJob



> [GuideContentGenerationJob](GuideContentGenerationJob) getGuidesJob(jobId)

Get the status of the guide content generation job.



Wraps GET /api/v2/guides/jobs/{jobId}  

Requires ALL permissions: 

* aiStudio:guideJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // jobId

// Code example
AIStudioAPI.getGuidesJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getGuidesJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| jobId | |


### Return type

[**GuideContentGenerationJob**](GuideContentGenerationJob)


## getGuidesTranscriptsDiscoverySnapshotId



> [GetDiscoveryResponse](GetDiscoveryResponse) getGuidesTranscriptsDiscoverySnapshotId(snapshotId)

Get the status of a discovery snapshot.



Wraps GET /api/v2/guides/transcripts/discovery/{snapshotId}  

Requires ALL permissions: 

* aiStudio:guideJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let snapshotId: String = "" // Snapshot ID

// Code example
AIStudioAPI.getGuidesTranscriptsDiscoverySnapshotId(snapshotId: snapshotId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getGuidesTranscriptsDiscoverySnapshotId was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **snapshotId** | **String**| Snapshot ID | |


### Return type

[**GetDiscoveryResponse**](GetDiscoveryResponse)


## getGuidesTranscriptsSnapshotGenerate



> [GetGenerationResponse](GetGenerationResponse) getGuidesTranscriptsSnapshotGenerate(snapshotId, rfcName)

Get the status of a guide generation job.



Wraps GET /api/v2/guides/transcripts/snapshots/{snapshotId}/generate  

Requires ALL permissions: 

* aiStudio:guideJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let snapshotId: String = "" // Snapshot ID
let rfcName: String = "" // RFC name

// Code example
AIStudioAPI.getGuidesTranscriptsSnapshotGenerate(snapshotId: snapshotId, rfcName: rfcName) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.getGuidesTranscriptsSnapshotGenerate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **snapshotId** | **String**| Snapshot ID | |
| **rfcName** | **String**| RFC name | |


### Return type

[**GetGenerationResponse**](GetGenerationResponse)


## patchAgenticVirtualagent



> [AgenticVirtualAgent](AgenticVirtualAgent) patchAgenticVirtualagent(virtualAgentId, body)

Update a virtual agent.



Wraps PATCH /api/v2/agentic/virtualagents/{virtualAgentId}  

Requires ALL permissions: 

* agentic:virtualAgent:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let virtualAgentId: String = "" // Virtual Agent ID
let body: UpdateAgenticVirtualAgent = new UpdateAgenticVirtualAgent(...) // 

// Code example
AIStudioAPI.patchAgenticVirtualagent(virtualAgentId: virtualAgentId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.patchAgenticVirtualagent was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualAgentId** | **String**| Virtual Agent ID | |
| **body** | [**UpdateAgenticVirtualAgent**](UpdateAgenticVirtualAgent)|  | |


### Return type

[**AgenticVirtualAgent**](AgenticVirtualAgent)


## patchGuide



> [Guide](Guide) patchGuide(guideId, body)

Update a guide.



Wraps PATCH /api/v2/guides/{guideId}  

Requires ALL permissions: 

* aiStudio:guide:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let guideId: String = "" // Guide ID
let body: UpdateGuide = new UpdateGuide(...) // 

// Code example
AIStudioAPI.patchGuide(guideId: guideId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.patchGuide was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **guideId** | **String**| Guide ID | |
| **body** | [**UpdateGuide**](UpdateGuide)|  | |


### Return type

[**Guide**](Guide)


## patchGuideVersion



> [GuideVersion](GuideVersion) patchGuideVersion(guideId, versionId, body)

Update a guide version.



Wraps PATCH /api/v2/guides/{guideId}/versions/{versionId}  

Requires ALL permissions: 

* aiStudio:guideVersion:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let guideId: String = "" // Guide ID
let versionId: String = "" // Version ID
let body: UpdateGuideVersion = new UpdateGuideVersion(...) // 

// Code example
AIStudioAPI.patchGuideVersion(guideId: guideId, versionId: versionId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.patchGuideVersion was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **guideId** | **String**| Guide ID | |
| **versionId** | **String**| Version ID | |
| **body** | [**UpdateGuideVersion**](UpdateGuideVersion)|  | |


### Return type

[**GuideVersion**](GuideVersion)


## postAgenticVirtualagentVersionJobs



> [AgenticVirtualAgentVersionPublishJob](AgenticVirtualAgentVersionPublishJob) postAgenticVirtualagentVersionJobs(virtualAgentId, versionId, body)

Start the publishing of a virtual agent version.



Wraps POST /api/v2/agentic/virtualagents/{virtualAgentId}/versions/{versionId}/jobs  

Requires ALL permissions: 

* agentic:virtualAgentVersionJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let virtualAgentId: String = "" // Virtual Agent ID
let versionId: String = "" // Version ID
let body: AgenticVirtualAgentVersionPublishJobRequest = new AgenticVirtualAgentVersionPublishJobRequest(...) // 

// Code example
AIStudioAPI.postAgenticVirtualagentVersionJobs(virtualAgentId: virtualAgentId, versionId: versionId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postAgenticVirtualagentVersionJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virtualAgentId** | **String**| Virtual Agent ID | |
| **versionId** | **String**| Version ID | |
| **body** | [**AgenticVirtualAgentVersionPublishJobRequest**](AgenticVirtualAgentVersionPublishJobRequest)|  | |


### Return type

[**AgenticVirtualAgentVersionPublishJob**](AgenticVirtualAgentVersionPublishJob)


## postAgenticVirtualagents



> [AgenticVirtualAgent](AgenticVirtualAgent) postAgenticVirtualagents(body)

Create a virtual agent.



Wraps POST /api/v2/agentic/virtualagents  

Requires ALL permissions: 

* agentic:virtualAgent:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: CreateAgenticVirtualAgent = new CreateAgenticVirtualAgent(...) // 

// Code example
AIStudioAPI.postAgenticVirtualagents(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postAgenticVirtualagents was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**CreateAgenticVirtualAgent**](CreateAgenticVirtualAgent)|  | |


### Return type

[**AgenticVirtualAgent**](AgenticVirtualAgent)


## postConversationsEmailsSummariesPreview



> Void postConversationsEmailsSummariesPreview(body)

Trigger summary preview event generation.



Wraps POST /api/v2/conversations/emails/summaries/preview  

Requires ALL permissions: 

* aiStudio:summaryPreview:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: EmailSummarySettingWithTranscript = new EmailSummarySettingWithTranscript(...) // 

// Code example
AIStudioAPI.postConversationsEmailsSummariesPreview(body: body) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("AIStudioAPI.postConversationsEmailsSummariesPreview was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**EmailSummarySettingWithTranscript**](EmailSummarySettingWithTranscript)|  | |


### Return type

`nil` (empty response body)


## postConversationsEmailsSummariesSettings



> [EmailSummarySetting](EmailSummarySetting) postConversationsEmailsSummariesSettings(body)

Create an email summary setting.



Wraps POST /api/v2/conversations/emails/summaries/settings  

Requires ALL permissions: 

* aiStudio:summaryConfig:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: EmailSummarySetting = new EmailSummarySetting(...) // 

// Code example
AIStudioAPI.postConversationsEmailsSummariesSettings(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postConversationsEmailsSummariesSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**EmailSummarySetting**](EmailSummarySetting)|  | |


### Return type

[**EmailSummarySetting**](EmailSummarySetting)


## postConversationsSummariesPreview



> Void postConversationsSummariesPreview(body)

Trigger summary preview event generation.



Wraps POST /api/v2/conversations/summaries/preview  

Requires ALL permissions: 

* aiStudio:summaryPreview:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: SummarySettingWithTranscript = new SummarySettingWithTranscript(...) // 

// Code example
AIStudioAPI.postConversationsSummariesPreview(body: body) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("AIStudioAPI.postConversationsSummariesPreview was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**SummarySettingWithTranscript**](SummarySettingWithTranscript)|  | |


### Return type

`nil` (empty response body)


## postConversationsSummariesSettings



> [SummarySetting](SummarySetting) postConversationsSummariesSettings(body)

Create a summary setting.



Wraps POST /api/v2/conversations/summaries/settings  

Requires ALL permissions: 

* aiStudio:summaryConfig:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: SummarySetting = new SummarySetting(...) // 

// Code example
AIStudioAPI.postConversationsSummariesSettings(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postConversationsSummariesSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**SummarySetting**](SummarySetting)|  | |


### Return type

[**SummarySetting**](SummarySetting)


## postGuideSessionTurns



> [GuideSessionTurnResponse](GuideSessionTurnResponse) postGuideSessionTurns(guideId, guideSessionId, body)

Add a turn to a guide session.

Creates a new turn in the specified guide session with the provided request data. If the session ID doesn&#39;t exist, a new session will be created automatically.



Wraps POST /api/v2/guides/{guideId}/sessions/{guideSessionId}/turns  

Requires ALL permissions: 

* aiStudio:guideSessionTurn:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let guideId: String = "" // Guide ID
let guideSessionId: String = "" // Guide Session ID
let body: GuideSessionTurnRequest = new GuideSessionTurnRequest(...) // 

// Code example
AIStudioAPI.postGuideSessionTurns(guideId: guideId, guideSessionId: guideSessionId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postGuideSessionTurns was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **guideId** | **String**| Guide ID | |
| **guideSessionId** | **String**| Guide Session ID | |
| **body** | [**GuideSessionTurnRequest**](GuideSessionTurnRequest)|  | |


### Return type

[**GuideSessionTurnResponse**](GuideSessionTurnResponse)


## postGuideVersionJobs



> [GuideVersionPublishJob](GuideVersionPublishJob) postGuideVersionJobs(guideId, versionId, body)

Start the publishing of a guide version.



Wraps POST /api/v2/guides/{guideId}/versions/{versionId}/jobs  

Requires ALL permissions: 

* aiStudio:guideVersionJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let guideId: String = "" // Guide ID
let versionId: String = "" // Version ID
let body: GuideVersionPublishJobRequest = new GuideVersionPublishJobRequest(...) // 

// Code example
AIStudioAPI.postGuideVersionJobs(guideId: guideId, versionId: versionId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postGuideVersionJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **guideId** | **String**| Guide ID | |
| **versionId** | **String**| Version ID | |
| **body** | [**GuideVersionPublishJobRequest**](GuideVersionPublishJobRequest)|  | |


### Return type

[**GuideVersionPublishJob**](GuideVersionPublishJob)


## postGuideVersions



> [GuideVersion](GuideVersion) postGuideVersions(guideId, body)

Create a guide version.



Wraps POST /api/v2/guides/{guideId}/versions  

Requires ALL permissions: 

* aiStudio:guideVersion:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let guideId: String = "" // Guide ID
let body: CreateGuideVersion = new CreateGuideVersion(...) // 

// Code example
AIStudioAPI.postGuideVersions(guideId: guideId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postGuideVersions was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **guideId** | **String**| Guide ID | |
| **body** | [**CreateGuideVersion**](CreateGuideVersion)|  | [optional] |


### Return type

[**GuideVersion**](GuideVersion)


## postGuides



> [Guide](Guide) postGuides(body)

Create a guide.



Wraps POST /api/v2/guides  

Requires ALL permissions: 

* aiStudio:guide:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: CreateGuide = new CreateGuide(...) // 

// Code example
AIStudioAPI.postGuides(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postGuides was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**CreateGuide**](CreateGuide)|  | |


### Return type

[**Guide**](Guide)


## postGuidesJobs



> [GuideContentGenerationJob](GuideContentGenerationJob) postGuidesJobs(body)

Start a guide content generation job.



Wraps POST /api/v2/guides/jobs  

Requires ALL permissions: 

* aiStudio:guideJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: GenerateGuideContentRequest = new GenerateGuideContentRequest(...) // 

// Code example
AIStudioAPI.postGuidesJobs(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postGuidesJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**GenerateGuideContentRequest**](GenerateGuideContentRequest)|  | |


### Return type

[**GuideContentGenerationJob**](GuideContentGenerationJob)


## postGuidesTranscriptsDiscovery



> [DiscoveryResponse](DiscoveryResponse) postGuidesTranscriptsDiscovery(body)

Create a discovery job.



Wraps POST /api/v2/guides/transcripts/discovery  

Requires ALL permissions: 

* aiStudio:guideJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: DiscoveryRequest = new DiscoveryRequest(...) // 

// Code example
AIStudioAPI.postGuidesTranscriptsDiscovery(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postGuidesTranscriptsDiscovery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**DiscoveryRequest**](DiscoveryRequest)|  | |


### Return type

[**DiscoveryResponse**](DiscoveryResponse)


## postGuidesTranscriptsSnapshotGenerate



> [GenerateEntryResponse](GenerateEntryResponse) postGuidesTranscriptsSnapshotGenerate(snapshotId, body)

Create a guide generation job.



Wraps POST /api/v2/guides/transcripts/snapshots/{snapshotId}/generate  

Requires ALL permissions: 

* aiStudio:guideJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let snapshotId: String = "" // Snapshot ID
let body: GenerateEntryRequest = new GenerateEntryRequest(...) // 

// Code example
AIStudioAPI.postGuidesTranscriptsSnapshotGenerate(snapshotId: snapshotId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postGuidesTranscriptsSnapshotGenerate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **snapshotId** | **String**| Snapshot ID | |
| **body** | [**GenerateEntryRequest**](GenerateEntryRequest)|  | |


### Return type

[**GenerateEntryResponse**](GenerateEntryResponse)


## postGuidesUploads



> [UploadUrlResponse](UploadUrlResponse) postGuidesUploads(body)

Generate presigned URL for uploading a file content to generate guide



Wraps POST /api/v2/guides/uploads  

Requires ALL permissions: 

* aiStudio:guide:upload

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: UploadUrlRequest = new UploadUrlRequest(...) // query

// Code example
AIStudioAPI.postGuidesUploads(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.postGuidesUploads was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**UploadUrlRequest**](UploadUrlRequest)| query | |


### Return type

[**UploadUrlResponse**](UploadUrlResponse)


## putConversationsEmailsSummariesSetting



> [EmailSummarySetting](EmailSummarySetting) putConversationsEmailsSummariesSetting(summarySettingId, body)

Update an email summary setting.



Wraps PUT /api/v2/conversations/emails/summaries/settings/{summarySettingId}  

Requires ALL permissions: 

* aiStudio:summaryConfig:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let summarySettingId: String = "" // Summary setting id
let body: EmailSummarySetting = new EmailSummarySetting(...) // 

// Code example
AIStudioAPI.putConversationsEmailsSummariesSetting(summarySettingId: summarySettingId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.putConversationsEmailsSummariesSetting was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **summarySettingId** | **String**| Summary setting id | |
| **body** | [**EmailSummarySetting**](EmailSummarySetting)|  | |


### Return type

[**EmailSummarySetting**](EmailSummarySetting)


## putConversationsSummariesSetting



> [SummarySetting](SummarySetting) putConversationsSummariesSetting(summarySettingId, body)

Update a summary setting.



Wraps PUT /api/v2/conversations/summaries/settings/{summarySettingId}  

Requires ALL permissions: 

* aiStudio:summaryConfig:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let summarySettingId: String = "" // Summary setting id
let body: SummarySetting = new SummarySetting(...) // 

// Code example
AIStudioAPI.putConversationsSummariesSetting(summarySettingId: summarySettingId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("AIStudioAPI.putConversationsSummariesSetting was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **summarySettingId** | **String**| Summary setting id | |
| **body** | [**SummarySetting**](SummarySetting)|  | |


### Return type

[**SummarySetting**](SummarySetting)


_PureCloudPlatformClientV2@210.0.0_

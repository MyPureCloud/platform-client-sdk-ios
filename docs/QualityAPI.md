# QualityAPI

All URIs are relative to *https://api.mypurecloud.com*

| Method | Description |
| ------------- | ------------- |
| [**deleteAnalyticsEvaluationsAggregatesJob**](QualityAPI#deleteAnalyticsEvaluationsAggregatesJob) | Delete/cancel an async request for evaluation aggregates |
| [**deleteAnalyticsSurveysAggregatesJob**](QualityAPI#deleteAnalyticsSurveysAggregatesJob) | Delete/cancel an async request for survey aggregates |
| [**deleteQualityCalibration**](QualityAPI#deleteQualityCalibration) | Delete a calibration by id. |
| [**deleteQualityConversationEvaluation**](QualityAPI#deleteQualityConversationEvaluation) | Delete an evaluation |
| [**deleteQualityForm**](QualityAPI#deleteQualityForm) | Delete an evaluation form. |
| [**deleteQualityFormsEvaluation**](QualityAPI#deleteQualityFormsEvaluation) | Delete an evaluation form. |
| [**deleteQualityFormsSurvey**](QualityAPI#deleteQualityFormsSurvey) | Delete a survey form. |
| [**deleteQualityProgramAgentscoringrule**](QualityAPI#deleteQualityProgramAgentscoringrule) | Delete an Agent Scoring Rule |
| [**getAnalyticsEvaluationsAggregatesJob**](QualityAPI#getAnalyticsEvaluationsAggregatesJob) | Get status for async query for evaluation aggregates |
| [**getAnalyticsEvaluationsAggregatesJobResults**](QualityAPI#getAnalyticsEvaluationsAggregatesJobResults) | Fetch a page of results for an async aggregates query |
| [**getAnalyticsSurveysAggregatesJob**](QualityAPI#getAnalyticsSurveysAggregatesJob) | Get status for async query for survey aggregates |
| [**getAnalyticsSurveysAggregatesJobResults**](QualityAPI#getAnalyticsSurveysAggregatesJobResults) | Fetch a page of results for an async aggregates query |
| [**getQualityAgentsActivity**](QualityAPI#getQualityAgentsActivity) | Gets a list of Agent Activities |
| [**getQualityCalibration**](QualityAPI#getQualityCalibration) | Get a calibration by id.  Requires either calibrator id or conversation id |
| [**getQualityCalibrations**](QualityAPI#getQualityCalibrations) | Get the list of calibrations |
| [**getQualityConversationEvaluation**](QualityAPI#getQualityConversationEvaluation) | Get an evaluation |
| [**getQualityConversationSurveys**](QualityAPI#getQualityConversationSurveys) | Get the surveys for a conversation |
| [**getQualityConversationsAuditsQueryTransactionId**](QualityAPI#getQualityConversationsAuditsQueryTransactionId) | Get status of audit query execution |
| [**getQualityConversationsAuditsQueryTransactionIdResults**](QualityAPI#getQualityConversationsAuditsQueryTransactionIdResults) | Get results of audit query |
| [**getQualityEvaluationsQuery**](QualityAPI#getQualityEvaluationsQuery) | Queries Evaluations and returns a paged list |
| [**getQualityEvaluatorsActivity**](QualityAPI#getQualityEvaluatorsActivity) | Get an evaluator activity. To ensure optimal performance and prevent timeouts when processing large datasets, startTime and endTime fields are highly recommended for all requests. |
| [**getQualityForm**](QualityAPI#getQualityForm) | Get an evaluation form |
| [**getQualityFormVersions**](QualityAPI#getQualityFormVersions) | Gets all the revisions for a specific evaluation. |
| [**getQualityForms**](QualityAPI#getQualityForms) | Get the list of evaluation forms. If you set \&quot;expand&#x3D;publishHistory\&quot;, then you will be able to get published versions for each corresponding evaluation form. |
| [**getQualityFormsEvaluation**](QualityAPI#getQualityFormsEvaluation) | Get an evaluation form |
| [**getQualityFormsEvaluationVersions**](QualityAPI#getQualityFormsEvaluationVersions) | Gets all the revisions for a specific evaluation. |
| [**getQualityFormsEvaluations**](QualityAPI#getQualityFormsEvaluations) | Get the list of evaluation forms |
| [**getQualityFormsEvaluationsBulk**](QualityAPI#getQualityFormsEvaluationsBulk) | Retrieve a list of evaluation forms by their ids |
| [**getQualityFormsEvaluationsBulkContexts**](QualityAPI#getQualityFormsEvaluationsBulkContexts) | Retrieve a list of the latest published evaluation form versions by context ids |
| [**getQualityFormsSurvey**](QualityAPI#getQualityFormsSurvey) | Get a survey form |
| [**getQualityFormsSurveyVersions**](QualityAPI#getQualityFormsSurveyVersions) | Gets all the revisions for a specific survey. |
| [**getQualityFormsSurveys**](QualityAPI#getQualityFormsSurveys) | Get the list of survey forms. If you set \&quot;expand&#x3D;publishHistory\&quot;, then you will be able to get published versions for each corresponding survey form. |
| [**getQualityFormsSurveysBulk**](QualityAPI#getQualityFormsSurveysBulk) | Retrieve a list of survey forms by their ids |
| [**getQualityFormsSurveysBulkContexts**](QualityAPI#getQualityFormsSurveysBulkContexts) | Retrieve a list of the latest form versions by context ids |
| [**getQualityProgramAgentscoringrule**](QualityAPI#getQualityProgramAgentscoringrule) | Get an Agent Scoring Rule |
| [**getQualityProgramAgentscoringrules**](QualityAPI#getQualityProgramAgentscoringrules) | Get Agent Scoring Rules for a program |
| [**getQualityPublishedform**](QualityAPI#getQualityPublishedform) | Get the published evaluation forms. |
| [**getQualityPublishedforms**](QualityAPI#getQualityPublishedforms) | Get the published evaluation forms. |
| [**getQualityPublishedformsEvaluation**](QualityAPI#getQualityPublishedformsEvaluation) | Get the most recent published version of an evaluation form. |
| [**getQualityPublishedformsEvaluations**](QualityAPI#getQualityPublishedformsEvaluations) | Get the published evaluation forms. |
| [**getQualityPublishedformsEvaluationsDivisionview**](QualityAPI#getQualityPublishedformsEvaluationsDivisionview) | Get the most recent published version of an evaluation form across any division. |
| [**getQualityPublishedformsEvaluationsDivisionviews**](QualityAPI#getQualityPublishedformsEvaluationsDivisionviews) | Get the published evaluation forms across any division. |
| [**getQualityPublishedformsSurvey**](QualityAPI#getQualityPublishedformsSurvey) | Get the most recent published version of a survey form. |
| [**getQualityPublishedformsSurveys**](QualityAPI#getQualityPublishedformsSurveys) | Get the published survey forms. |
| [**getQualityPublishedformsSurveysDivisionview**](QualityAPI#getQualityPublishedformsSurveysDivisionview) | Get the most recent published version of an enabled survey form across any division. |
| [**getQualityPublishedformsSurveysDivisionviews**](QualityAPI#getQualityPublishedformsSurveysDivisionviews) | Get the published and enabled survey forms across any division. |
| [**getQualitySurvey**](QualityAPI#getQualitySurvey) | Get a survey for a conversation |
| [**getQualitySurveysScorable**](QualityAPI#getQualitySurveysScorable) | Get a survey as an end-customer, for the purposes of scoring it. |
| [**patchQualityFormsSurvey**](QualityAPI#patchQualityFormsSurvey) | Disable a particular version of a survey form and invalidates any invitations that have already been sent to customers using this version of the form. |
| [**postAnalyticsEvaluationsAggregatesJobs**](QualityAPI#postAnalyticsEvaluationsAggregatesJobs) | Query for evaluation aggregates asynchronously |
| [**postAnalyticsEvaluationsAggregatesQuery**](QualityAPI#postAnalyticsEvaluationsAggregatesQuery) | Query for evaluation aggregates |
| [**postAnalyticsSurveysAggregatesJobs**](QualityAPI#postAnalyticsSurveysAggregatesJobs) | Query for survey aggregates asynchronously |
| [**postAnalyticsSurveysAggregatesQuery**](QualityAPI#postAnalyticsSurveysAggregatesQuery) | Query for survey aggregates |
| [**postQualityCalibrations**](QualityAPI#postQualityCalibrations) | Create a calibration |
| [**postQualityConversationEvaluations**](QualityAPI#postQualityConversationEvaluations) | Create an evaluation |
| [**postQualityConversationsAuditsQuery**](QualityAPI#postQualityConversationsAuditsQuery) | Create audit query execution |
| [**postQualityEvaluationsAggregatesQueryMe**](QualityAPI#postQualityEvaluationsAggregatesQueryMe) | Query for evaluation aggregates for the current user |
| [**postQualityEvaluationsScoring**](QualityAPI#postQualityEvaluationsScoring) | Score evaluation |
| [**postQualityEvaluationsSearch**](QualityAPI#postQualityEvaluationsSearch) | Search evaluations based along specified criteria |
| [**postQualityForms**](QualityAPI#postQualityForms) | Create an evaluation form. |
| [**postQualityFormsEvaluations**](QualityAPI#postQualityFormsEvaluations) | Create an evaluation form. |
| [**postQualityFormsSurveys**](QualityAPI#postQualityFormsSurveys) | Create a survey form. |
| [**postQualityProgramAgentscoringrules**](QualityAPI#postQualityProgramAgentscoringrules) | Create an Agent Scoring Rule |
| [**postQualityPublishedforms**](QualityAPI#postQualityPublishedforms) | Publish an evaluation form. |
| [**postQualityPublishedformsEvaluations**](QualityAPI#postQualityPublishedformsEvaluations) | Publish an evaluation form. |
| [**postQualityPublishedformsSurveys**](QualityAPI#postQualityPublishedformsSurveys) | Publish a survey form. |
| [**postQualitySurveys**](QualityAPI#postQualitySurveys) | Create a survey for a conversation |
| [**postQualitySurveysScoring**](QualityAPI#postQualitySurveysScoring) | Score survey |
| [**putQualityCalibration**](QualityAPI#putQualityCalibration) | Update a calibration to the specified calibration via PUT.  Editable fields include: evaluators, expertEvaluator, and scoringIndex |
| [**putQualityConversationEvaluation**](QualityAPI#putQualityConversationEvaluation) | Update an evaluation |
| [**putQualityForm**](QualityAPI#putQualityForm) | Update an evaluation form. |
| [**putQualityFormsEvaluation**](QualityAPI#putQualityFormsEvaluation) | Update an evaluation form. |
| [**putQualityFormsEvaluationAiscoringSettings**](QualityAPI#putQualityFormsEvaluationAiscoringSettings) | Update the AI Scoring settings of an evaluation form. |
| [**putQualityFormsSurvey**](QualityAPI#putQualityFormsSurvey) | Update a survey form. |
| [**putQualityProgramAgentscoringrule**](QualityAPI#putQualityProgramAgentscoringrule) | Update an Agent Scoring Rule |
| [**putQualitySurveysScorable**](QualityAPI#putQualitySurveysScorable) | Update a survey as an end-customer, for the purposes of scoring it. |
{: class="table-striped"}


## deleteAnalyticsEvaluationsAggregatesJob



> Void deleteAnalyticsEvaluationsAggregatesJob(jobId)

Delete/cancel an async request for evaluation aggregates



Wraps DELETE /api/v2/analytics/evaluations/aggregates/jobs/{jobId}  

Requires ANY permissions: 

* analytics:evaluationAggregate:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // jobId

// Code example
QualityAPI.deleteAnalyticsEvaluationsAggregatesJob(jobId: jobId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("QualityAPI.deleteAnalyticsEvaluationsAggregatesJob was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| jobId | |


### Return type

`nil` (empty response body)


## deleteAnalyticsSurveysAggregatesJob



> Void deleteAnalyticsSurveysAggregatesJob(jobId)

Delete/cancel an async request for survey aggregates



Wraps DELETE /api/v2/analytics/surveys/aggregates/jobs/{jobId}  

Requires ANY permissions: 

* analytics:surveyAggregate:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // jobId

// Code example
QualityAPI.deleteAnalyticsSurveysAggregatesJob(jobId: jobId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("QualityAPI.deleteAnalyticsSurveysAggregatesJob was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| jobId | |


### Return type

`nil` (empty response body)


## deleteQualityCalibration



> [Calibration](Calibration) deleteQualityCalibration(calibrationId, calibratorId)

Delete a calibration by id.



Wraps DELETE /api/v2/quality/calibrations/{calibrationId}  

Requires ANY permissions: 

* quality:calibration:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let calibrationId: String = "" // Calibration ID
let calibratorId: String = "" // calibratorId

// Code example
QualityAPI.deleteQualityCalibration(calibrationId: calibrationId, calibratorId: calibratorId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.deleteQualityCalibration was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **calibrationId** | **String**| Calibration ID | |
| **calibratorId** | **String**| calibratorId | |


### Return type

[**Calibration**](Calibration)


## deleteQualityConversationEvaluation



> [EvaluationResponse](EvaluationResponse) deleteQualityConversationEvaluation(conversationId, evaluationId, expand)

Delete an evaluation



Wraps DELETE /api/v2/quality/conversations/{conversationId}/evaluations/{evaluationId}  

Requires ANY permissions: 

* quality:evaluation:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let conversationId: String = "" // conversationId
let evaluationId: String = "" // evaluationId
let expand: String = "" // evaluatorId, evaluationForm

// Code example
QualityAPI.deleteQualityConversationEvaluation(conversationId: conversationId, evaluationId: evaluationId, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.deleteQualityConversationEvaluation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **conversationId** | **String**| conversationId | |
| **evaluationId** | **String**| evaluationId | |
| **expand** | **String**| evaluatorId, evaluationForm | [optional] |


### Return type

[**EvaluationResponse**](EvaluationResponse)


## deleteQualityForm



> Void deleteQualityForm(formId)

Delete an evaluation form.



Wraps DELETE /api/v2/quality/forms/{formId}  

Requires ANY permissions: 

* quality:evaluationForm:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID

// Code example
QualityAPI.deleteQualityForm(formId: formId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("QualityAPI.deleteQualityForm was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |


### Return type

`nil` (empty response body)


## deleteQualityFormsEvaluation



> Void deleteQualityFormsEvaluation(formId)

Delete an evaluation form.



Wraps DELETE /api/v2/quality/forms/evaluations/{formId}  

Requires ANY permissions: 

* quality:evaluationForm:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID

// Code example
QualityAPI.deleteQualityFormsEvaluation(formId: formId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("QualityAPI.deleteQualityFormsEvaluation was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |


### Return type

`nil` (empty response body)


## deleteQualityFormsSurvey



> Void deleteQualityFormsSurvey(formId)

Delete a survey form.



Wraps DELETE /api/v2/quality/forms/surveys/{formId}  

Requires ALL permissions: 

* quality:surveyForm:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID

// Code example
QualityAPI.deleteQualityFormsSurvey(formId: formId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("QualityAPI.deleteQualityFormsSurvey was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |


### Return type

`nil` (empty response body)


## deleteQualityProgramAgentscoringrule



> Void deleteQualityProgramAgentscoringrule(programId, ruleId)

Delete an Agent Scoring Rule



Wraps DELETE /api/v2/quality/programs/{programId}/agentscoringrules/{ruleId}  

Requires ANY permissions: 

* quality:scoringRule:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let programId: String = "" // Program ID from Speech and Text Analytics
let ruleId: String = "" // Agent Scoring Rule ID

// Code example
QualityAPI.deleteQualityProgramAgentscoringrule(programId: programId, ruleId: ruleId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("QualityAPI.deleteQualityProgramAgentscoringrule was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **programId** | **String**| Program ID from Speech and Text Analytics | |
| **ruleId** | **String**| Agent Scoring Rule ID | |


### Return type

`nil` (empty response body)


## getAnalyticsEvaluationsAggregatesJob



> [AsyncQueryStatus](AsyncQueryStatus) getAnalyticsEvaluationsAggregatesJob(jobId)

Get status for async query for evaluation aggregates



Wraps GET /api/v2/analytics/evaluations/aggregates/jobs/{jobId}  

Requires ANY permissions: 

* analytics:evaluationAggregate:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // jobId

// Code example
QualityAPI.getAnalyticsEvaluationsAggregatesJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getAnalyticsEvaluationsAggregatesJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| jobId | |


### Return type

[**AsyncQueryStatus**](AsyncQueryStatus)


## getAnalyticsEvaluationsAggregatesJobResults



> [EvaluationAsyncAggregateQueryResponse](EvaluationAsyncAggregateQueryResponse) getAnalyticsEvaluationsAggregatesJobResults(jobId, cursor)

Fetch a page of results for an async aggregates query



Wraps GET /api/v2/analytics/evaluations/aggregates/jobs/{jobId}/results  

Requires ANY permissions: 

* analytics:evaluationAggregate:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // jobId
let cursor: String = "" // Cursor token to retrieve next page

// Code example
QualityAPI.getAnalyticsEvaluationsAggregatesJobResults(jobId: jobId, cursor: cursor) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getAnalyticsEvaluationsAggregatesJobResults was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| jobId | |
| **cursor** | **String**| Cursor token to retrieve next page | [optional] |


### Return type

[**EvaluationAsyncAggregateQueryResponse**](EvaluationAsyncAggregateQueryResponse)


## getAnalyticsSurveysAggregatesJob



> [AsyncQueryStatus](AsyncQueryStatus) getAnalyticsSurveysAggregatesJob(jobId)

Get status for async query for survey aggregates



Wraps GET /api/v2/analytics/surveys/aggregates/jobs/{jobId}  

Requires ANY permissions: 

* analytics:surveyAggregate:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // jobId

// Code example
QualityAPI.getAnalyticsSurveysAggregatesJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getAnalyticsSurveysAggregatesJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| jobId | |


### Return type

[**AsyncQueryStatus**](AsyncQueryStatus)


## getAnalyticsSurveysAggregatesJobResults



> [SurveyAsyncAggregateQueryResponse](SurveyAsyncAggregateQueryResponse) getAnalyticsSurveysAggregatesJobResults(jobId, cursor)

Fetch a page of results for an async aggregates query



Wraps GET /api/v2/analytics/surveys/aggregates/jobs/{jobId}/results  

Requires ANY permissions: 

* analytics:surveyAggregate:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // jobId
let cursor: String = "" // Cursor token to retrieve next page

// Code example
QualityAPI.getAnalyticsSurveysAggregatesJobResults(jobId: jobId, cursor: cursor) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getAnalyticsSurveysAggregatesJobResults was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| jobId | |
| **cursor** | **String**| Cursor token to retrieve next page | [optional] |


### Return type

[**SurveyAsyncAggregateQueryResponse**](SurveyAsyncAggregateQueryResponse)


## getQualityAgentsActivity



> [AgentActivityEntityListing](AgentActivityEntityListing) getQualityAgentsActivity(pageSize, pageNumber, sortBy, expand, nextPage, previousPage, startTime, endTime, agentUserId, evaluatorUserId, name, group, agentTeamId, formContextId, userState)

Gets a list of Agent Activities

Each item on the list shows one agent&#39;s evaluation activity comprised of the number of evaluations and the highest, average, and lowest standard and critical scores, as well as a sub list showing the number and average score of evaluations for each evaluator for that agent.  evaluatorUserId, startTime, and endTime are all filtering criteria. If specified, the only evaluations used to compile the agent activity response will be ones that match the filtering criteria. agentUserId, name, group, and agentTeamId are all agent selection criteria. criteria.  If one or more agent selection criteria are specified, then the returned activity will include users that match the criteria even if those users did not have any agent activity or evaluations that do not match any filtering criteria.  If no agent selection criteria are specified but an evaluatorUserId is, then the returned activity will be only for those agents that had evaluations where the evaluator is the evaluatorUserId.  If no agent selection criteria are specified and no evaluatorUserId is specified, then the returned activity will be for all users



Wraps GET /api/v2/quality/agents/activity  

Requires ANY permissions: 

* quality:evaluation:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageSize: Int = 0 // The total page size requested
let pageNumber: Int = 0 // The page number requested
let sortBy: String = "" // variable name requested to sort by
let expand: [String] = [""] // variable name requested by expand list
let nextPage: String = "" // next page token
let previousPage: String = "" // Previous page token
let startTime: Date = new Date(...) // Start time of agent activity based on assigned date. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z
let endTime: Date = new Date(...) // End time of agent activity based on assigned date. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z
let agentUserId: [String] = [""] // user id of agent requested
let evaluatorUserId: String = "" // user id of the evaluator
let name: String = "" // name
let group: String = "" // group id
let agentTeamId: String = "" // team id of agents requested
let formContextId: String = "" // shared id between form versions
let userState: QualityAPI.UserState_getQualityAgentsActivity = QualityAPI.UserState_getQualityAgentsActivity.enummember // 'Legacy' fetches active and inactive users when evaluatorUserId or no user filters are supplied; otherwise fetches active users.  'Any' fetches users of 'active', 'inactive' and 'deleted' states.

// Code example
QualityAPI.getQualityAgentsActivity(pageSize: pageSize, pageNumber: pageNumber, sortBy: sortBy, expand: expand, nextPage: nextPage, previousPage: previousPage, startTime: startTime, endTime: endTime, agentUserId: agentUserId, evaluatorUserId: evaluatorUserId, name: name, group: group, agentTeamId: agentTeamId, formContextId: formContextId, userState: userState) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityAgentsActivity was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageSize** | **Int**| The total page size requested | [optional] |
| **pageNumber** | **Int**| The page number requested | [optional] |
| **sortBy** | **String**| variable name requested to sort by | [optional] |
| **expand** | [**[String]**](String)| variable name requested by expand list | [optional] |
| **nextPage** | **String**| next page token | [optional] |
| **previousPage** | **String**| Previous page token | [optional] |
| **startTime** | **Date**| Start time of agent activity based on assigned date. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | [optional] |
| **endTime** | **Date**| End time of agent activity based on assigned date. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | [optional] |
| **agentUserId** | [**[String]**](String)| user id of agent requested | [optional] |
| **evaluatorUserId** | **String**| user id of the evaluator | [optional] |
| **name** | **String**| name | [optional] |
| **group** | **String**| group id | [optional] |
| **agentTeamId** | **String**| team id of agents requested | [optional] |
| **formContextId** | **String**| shared id between form versions | [optional] |
| **userState** | **String**| 'Legacy' fetches active and inactive users when evaluatorUserId or no user filters are supplied; otherwise fetches active users.  'Any' fetches users of 'active', 'inactive' and 'deleted' states. | [optional]<br />**Values**: any ("Any"), legacy ("Legacy") |


### Return type

[**AgentActivityEntityListing**](AgentActivityEntityListing)


## getQualityCalibration



> [Calibration](Calibration) getQualityCalibration(calibrationId, calibratorId, conversationId)

Get a calibration by id.  Requires either calibrator id or conversation id



Wraps GET /api/v2/quality/calibrations/{calibrationId}  

Requires ANY permissions: 

* quality:calibration:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let calibrationId: String = "" // Calibration ID
let calibratorId: String = "" // calibratorId
let conversationId: String = "" // conversationId

// Code example
QualityAPI.getQualityCalibration(calibrationId: calibrationId, calibratorId: calibratorId, conversationId: conversationId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityCalibration was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **calibrationId** | **String**| Calibration ID | |
| **calibratorId** | **String**| calibratorId | [optional] |
| **conversationId** | **String**| conversationId | [optional] |


### Return type

[**Calibration**](Calibration)


## getQualityCalibrations



> [CalibrationEntityListing](CalibrationEntityListing) getQualityCalibrations(calibratorId, pageSize, pageNumber, sortBy, expand, nextPage, previousPage, conversationId, startTime, endTime)

Get the list of calibrations

NOTE: The count for total and pageCount might not be accurate when querying for a large number of calibrations. nextUri, if present, will indicate that there are more calibrations to fetch.



Wraps GET /api/v2/quality/calibrations  

Requires ANY permissions: 

* quality:calibration:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let calibratorId: String = "" // user id of calibrator
let pageSize: Int = 0 // The total page size requested
let pageNumber: Int = 0 // The page number requested
let sortBy: String = "" // variable name requested to sort by
let expand: [String] = [""] // variable name requested by expand list
let nextPage: String = "" // next page token
let previousPage: String = "" // Previous page token
let conversationId: String = "" // conversation id
let startTime: Date = new Date(...) // Beginning of the calibration query. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z
let endTime: Date = new Date(...) // end of the calibration query. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z

// Code example
QualityAPI.getQualityCalibrations(calibratorId: calibratorId, pageSize: pageSize, pageNumber: pageNumber, sortBy: sortBy, expand: expand, nextPage: nextPage, previousPage: previousPage, conversationId: conversationId, startTime: startTime, endTime: endTime) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityCalibrations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **calibratorId** | **String**| user id of calibrator | |
| **pageSize** | **Int**| The total page size requested | [optional] |
| **pageNumber** | **Int**| The page number requested | [optional] |
| **sortBy** | **String**| variable name requested to sort by | [optional] |
| **expand** | [**[String]**](String)| variable name requested by expand list | [optional] |
| **nextPage** | **String**| next page token | [optional] |
| **previousPage** | **String**| Previous page token | [optional] |
| **conversationId** | **String**| conversation id | [optional] |
| **startTime** | **Date**| Beginning of the calibration query. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | [optional] |
| **endTime** | **Date**| end of the calibration query. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | [optional] |


### Return type

[**CalibrationEntityListing**](CalibrationEntityListing)


## getQualityConversationEvaluation



> [EvaluationResponse](EvaluationResponse) getQualityConversationEvaluation(conversationId, evaluationId, expand)

Get an evaluation



Wraps GET /api/v2/quality/conversations/{conversationId}/evaluations/{evaluationId}  

Requires ANY permissions: 

* quality:evaluation:view
* quality:evaluation:assign
* quality:evaluation:release

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let conversationId: String = "" // conversationId
let evaluationId: String = "" // evaluationId
let expand: String = "" // agent, assignee, evaluator, evaluationForm

// Code example
QualityAPI.getQualityConversationEvaluation(conversationId: conversationId, evaluationId: evaluationId, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityConversationEvaluation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **conversationId** | **String**| conversationId | |
| **evaluationId** | **String**| evaluationId | |
| **expand** | **String**| agent, assignee, evaluator, evaluationForm | [optional] |


### Return type

[**EvaluationResponse**](EvaluationResponse)


## getQualityConversationSurveys



> [[Survey]](Survey) getQualityConversationSurveys(conversationId)

Get the surveys for a conversation



Wraps GET /api/v2/quality/conversations/{conversationId}/surveys  

Requires ANY permissions: 

* quality:survey:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let conversationId: String = "" // conversationId

// Code example
QualityAPI.getQualityConversationSurveys(conversationId: conversationId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityConversationSurveys was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **conversationId** | **String**| conversationId | |


### Return type

[**[Survey]**](Survey)


## getQualityConversationsAuditsQueryTransactionId



> [QualityAuditQueryExecutionStatusResponse](QualityAuditQueryExecutionStatusResponse) getQualityConversationsAuditsQueryTransactionId(transactionId)

Get status of audit query execution



Wraps GET /api/v2/quality/conversations/audits/query/{transactionId}  

Requires ALL permissions: 

* audits:interactionDetails:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let transactionId: String = "" // Transaction ID

// Code example
QualityAPI.getQualityConversationsAuditsQueryTransactionId(transactionId: transactionId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityConversationsAuditsQueryTransactionId was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **transactionId** | **String**| Transaction ID | |


### Return type

[**QualityAuditQueryExecutionStatusResponse**](QualityAuditQueryExecutionStatusResponse)


## getQualityConversationsAuditsQueryTransactionIdResults



> [QualityAuditQueryExecutionResultsResponse](QualityAuditQueryExecutionResultsResponse) getQualityConversationsAuditsQueryTransactionIdResults(transactionId, cursor, pageSize, expand)

Get results of audit query



Wraps GET /api/v2/quality/conversations/audits/query/{transactionId}/results  

Requires ALL permissions: 

* audits:interactionDetails:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let transactionId: String = "" // Transaction ID
let cursor: String = "" // Indicates where to resume query results (not required for first page)
let pageSize: Int = 0 // Page size
let expand: [String] = [""] // Which fields, if any, to expand

// Code example
QualityAPI.getQualityConversationsAuditsQueryTransactionIdResults(transactionId: transactionId, cursor: cursor, pageSize: pageSize, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityConversationsAuditsQueryTransactionIdResults was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **transactionId** | **String**| Transaction ID | |
| **cursor** | **String**| Indicates where to resume query results (not required for first page) | [optional] |
| **pageSize** | **Int**| Page size | [optional] |
| **expand** | [**[String]**](String)| Which fields, if any, to expand | [optional]<br />**Values**: user ("user") |


### Return type

[**QualityAuditQueryExecutionResultsResponse**](QualityAuditQueryExecutionResultsResponse)


## getQualityEvaluationsQuery



> [EvaluationEntityListing](EvaluationEntityListing) getQualityEvaluationsQuery(pageSize, pageNumber, expand, previousPage, conversationId, agentUserId, agentTeamId, evaluatorUserId, assigneeUserId, queueId, startTime, endTime, formContextId, evaluationState, isReleased, agentHasRead, expandAnswerTotalScores, maximum, sortOrder, includeDeletedUsers)

Queries Evaluations and returns a paged list

Query params must include one of conversationId, evaluatorUserId, agentUserId or assigneeUserId. When querying by agentUserId (and not conversationId or evaluatorUserId), the results are sorted by release date. Evaluations set to &#39;Never Release&#39; are omitted in this case. When querying by evaluatorUserId or conversationId (including when combined with agentUserId), the results are sorted by assigned date. NOTE: The count for total and pageCount might not be accurate when querying for a large number of evaluations. nextUri, if present, will indicate that there are more evaluations to fetch. The evaluation entities contained in the response might only contain a subset of all the properties listed below. It is often because a given property&#39;s value has not yet been populated or is not applicable in the current state of the evaluation. It might also be because the missing property in the response was not requested by the user.



Wraps GET /api/v2/quality/evaluations/query  

Requires ANY permissions: 

* quality:evaluation:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageSize: Int = 0 // The total page size requested
let pageNumber: Int = 0 // The page number requested
let expand: [String] = [""] // variable name requested by expand list
let previousPage: String = "" // Previous page token
let conversationId: String = "" // conversationId specified
let agentUserId: String = "" // user id of the agent
let agentTeamId: String = "" // team id of the agent
let evaluatorUserId: String = "" // evaluator user id
let assigneeUserId: String = "" // assignee user id
let queueId: String = "" // queue id
let startTime: String = "" // start time of the evaluation query
let endTime: String = "" // end time of the evaluation query
let formContextId: String = "" // shared id between form versions
let evaluationState: [String] = [""] // 
let isReleased: Bool = true // the evaluation has been released
let agentHasRead: Bool = true // agent has the evaluation
let expandAnswerTotalScores: Bool = true // get the total scores for evaluations. NOTE: The answers will only be populated if this parameter is set to true in the request.
let maximum: Int = 0 // the maximum number of results to return
let sortOrder: String = "" // NOTE: Does not work when conversationId is supplied.
let includeDeletedUsers: Bool = true // Allow returning an agent or evaluator user with a 'delete' status. Defaults to false.

// Code example
QualityAPI.getQualityEvaluationsQuery(pageSize: pageSize, pageNumber: pageNumber, expand: expand, previousPage: previousPage, conversationId: conversationId, agentUserId: agentUserId, agentTeamId: agentTeamId, evaluatorUserId: evaluatorUserId, assigneeUserId: assigneeUserId, queueId: queueId, startTime: startTime, endTime: endTime, formContextId: formContextId, evaluationState: evaluationState, isReleased: isReleased, agentHasRead: agentHasRead, expandAnswerTotalScores: expandAnswerTotalScores, maximum: maximum, sortOrder: sortOrder, includeDeletedUsers: includeDeletedUsers) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityEvaluationsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageSize** | **Int**| The total page size requested | [optional] |
| **pageNumber** | **Int**| The page number requested | [optional] |
| **expand** | [**[String]**](String)| variable name requested by expand list | [optional] |
| **previousPage** | **String**| Previous page token | [optional] |
| **conversationId** | **String**| conversationId specified | [optional] |
| **agentUserId** | **String**| user id of the agent | [optional] |
| **agentTeamId** | **String**| team id of the agent | [optional] |
| **evaluatorUserId** | **String**| evaluator user id | [optional] |
| **assigneeUserId** | **String**| assignee user id | [optional] |
| **queueId** | **String**| queue id | [optional] |
| **startTime** | **String**| start time of the evaluation query | [optional] |
| **endTime** | **String**| end time of the evaluation query | [optional] |
| **formContextId** | **String**| shared id between form versions | [optional] |
| **evaluationState** | [**[String]**](String)|  | [optional] |
| **isReleased** | **Bool**| the evaluation has been released | [optional] |
| **agentHasRead** | **Bool**| agent has the evaluation | [optional] |
| **expandAnswerTotalScores** | **Bool**| get the total scores for evaluations. NOTE: The answers will only be populated if this parameter is set to true in the request. | [optional] |
| **maximum** | **Int**| the maximum number of results to return | [optional] |
| **sortOrder** | **String**| NOTE: Does not work when conversationId is supplied. | [optional] |
| **includeDeletedUsers** | **Bool**| Allow returning an agent or evaluator user with a 'delete' status. Defaults to false. | [optional] |


### Return type

[**EvaluationEntityListing**](EvaluationEntityListing)


## getQualityEvaluatorsActivity



> [EvaluatorActivityEntityListing](EvaluatorActivityEntityListing) getQualityEvaluatorsActivity(pageSize, pageNumber, sortBy, expand, nextPage, previousPage, startTime, endTime, name, permission, group, agentTeamId)

Get an evaluator activity. To ensure optimal performance and prevent timeouts when processing large datasets, startTime and endTime fields are highly recommended for all requests.



Wraps GET /api/v2/quality/evaluators/activity  

Requires ANY permissions: 

* quality:evaluation:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageSize: Int = 0 // The total page size requested
let pageNumber: Int = 0 // The page number requested
let sortBy: String = "" // variable name requested to sort by
let expand: [String] = [""] // variable name requested by expand list
let nextPage: String = "" // next page token
let previousPage: String = "" // Previous page token
let startTime: Date = new Date(...) // The start time specified. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z
let endTime: Date = new Date(...) // The end time specified. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z
let name: String = "" // Evaluator name
let permission: [String] = [""] // permission strings
let group: String = "" // group id
let agentTeamId: String = "" // team id of agents to be considered

// Code example
QualityAPI.getQualityEvaluatorsActivity(pageSize: pageSize, pageNumber: pageNumber, sortBy: sortBy, expand: expand, nextPage: nextPage, previousPage: previousPage, startTime: startTime, endTime: endTime, name: name, permission: permission, group: group, agentTeamId: agentTeamId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityEvaluatorsActivity was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageSize** | **Int**| The total page size requested | [optional] |
| **pageNumber** | **Int**| The page number requested | [optional] |
| **sortBy** | **String**| variable name requested to sort by | [optional] |
| **expand** | [**[String]**](String)| variable name requested by expand list | [optional] |
| **nextPage** | **String**| next page token | [optional] |
| **previousPage** | **String**| Previous page token | [optional] |
| **startTime** | **Date**| The start time specified. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | [optional] |
| **endTime** | **Date**| The end time specified. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | [optional] |
| **name** | **String**| Evaluator name | [optional] |
| **permission** | [**[String]**](String)| permission strings | [optional] |
| **group** | **String**| group id | [optional] |
| **agentTeamId** | **String**| team id of agents to be considered | [optional] |


### Return type

[**EvaluatorActivityEntityListing**](EvaluatorActivityEntityListing)


## getQualityForm



> [EvaluationFormResponse](EvaluationFormResponse) getQualityForm(formId)

Get an evaluation form



Wraps GET /api/v2/quality/forms/{formId}  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID

// Code example
QualityAPI.getQualityForm(formId: formId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityForm was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |


### Return type

[**EvaluationFormResponse**](EvaluationFormResponse)


## getQualityFormVersions



> [EvaluationFormResponseEntityListing](EvaluationFormResponseEntityListing) getQualityFormVersions(formId, pageSize, pageNumber, sortOrder)

Gets all the revisions for a specific evaluation.



Wraps GET /api/v2/quality/forms/{formId}/versions  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID
let pageSize: Int = 0 // Page size
let pageNumber: Int = 0 // Page number
let sortOrder: String = "" // Sort order

// Code example
QualityAPI.getQualityFormVersions(formId: formId, pageSize: pageSize, pageNumber: pageNumber, sortOrder: sortOrder) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityFormVersions was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |
| **pageSize** | **Int**| Page size | [optional] |
| **pageNumber** | **Int**| Page number | [optional] |
| **sortOrder** | **String**| Sort order | [optional] |


### Return type

[**EvaluationFormResponseEntityListing**](EvaluationFormResponseEntityListing)


## getQualityForms



> [EvaluationFormResponseEntityListing](EvaluationFormResponseEntityListing) getQualityForms(pageSize, pageNumber, sortBy, nextPage, previousPage, expand, name, sortOrder, evaluationFormType)

Get the list of evaluation forms. If you set \&quot;expand&#x3D;publishHistory\&quot;, then you will be able to get published versions for each corresponding evaluation form.



Wraps GET /api/v2/quality/forms  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageSize: Int = 0 // The total page size requested
let pageNumber: Int = 0 // The page number requested
let sortBy: String = "" // variable name requested to sort by
let nextPage: String = "" // next page token
let previousPage: String = "" // Previous page token
let expand: QualityAPI.Expand_getQualityForms = QualityAPI.Expand_getQualityForms.enummember // If 'expand=publishHistory', then each unpublished evaluation form includes a listing of its published versions
let name: String = "" // Name
let sortOrder: String = "" // Order to sort results, either asc or desc
let evaluationFormType: QualityAPI.EvaluationFormType_getQualityForms = QualityAPI.EvaluationFormType_getQualityForms.enummember // Return only forms of this type.

// Code example
QualityAPI.getQualityForms(pageSize: pageSize, pageNumber: pageNumber, sortBy: sortBy, nextPage: nextPage, previousPage: previousPage, expand: expand, name: name, sortOrder: sortOrder, evaluationFormType: evaluationFormType) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityForms was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageSize** | **Int**| The total page size requested | [optional] |
| **pageNumber** | **Int**| The page number requested | [optional] |
| **sortBy** | **String**| variable name requested to sort by | [optional] |
| **nextPage** | **String**| next page token | [optional] |
| **previousPage** | **String**| Previous page token | [optional] |
| **expand** | **String**| If 'expand=publishHistory', then each unpublished evaluation form includes a listing of its published versions | [optional]<br />**Values**: publishhistory ("publishHistory") |
| **name** | **String**| Name | [optional] |
| **sortOrder** | **String**| Order to sort results, either asc or desc | [optional] |
| **evaluationFormType** | **String**| Return only forms of this type. | [optional]<br />**Values**: traditional ("Traditional"), automated ("Automated") |


### Return type

[**EvaluationFormResponseEntityListing**](EvaluationFormResponseEntityListing)


## getQualityFormsEvaluation



> [EvaluationFormResponse](EvaluationFormResponse) getQualityFormsEvaluation(formId)

Get an evaluation form



Wraps GET /api/v2/quality/forms/evaluations/{formId}  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID

// Code example
QualityAPI.getQualityFormsEvaluation(formId: formId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityFormsEvaluation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |


### Return type

[**EvaluationFormResponse**](EvaluationFormResponse)


## getQualityFormsEvaluationVersions



> [EvaluationFormResponseEntityListing](EvaluationFormResponseEntityListing) getQualityFormsEvaluationVersions(formId, pageSize, pageNumber, sortOrder)

Gets all the revisions for a specific evaluation.



Wraps GET /api/v2/quality/forms/evaluations/{formId}/versions  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID
let pageSize: Int = 0 // Page size
let pageNumber: Int = 0 // Page number
let sortOrder: String = "" // Sort order

// Code example
QualityAPI.getQualityFormsEvaluationVersions(formId: formId, pageSize: pageSize, pageNumber: pageNumber, sortOrder: sortOrder) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityFormsEvaluationVersions was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |
| **pageSize** | **Int**| Page size | [optional] |
| **pageNumber** | **Int**| Page number | [optional] |
| **sortOrder** | **String**| Sort order | [optional] |


### Return type

[**EvaluationFormResponseEntityListing**](EvaluationFormResponseEntityListing)


## getQualityFormsEvaluations



> [EvaluationFormResponseEntityListing](EvaluationFormResponseEntityListing) getQualityFormsEvaluations(pageSize, pageNumber, sortBy, nextPage, previousPage, expand, name, sortOrder, evaluationFormType)

Get the list of evaluation forms

By default, \&quot;published\&quot; field is always returned as false for all evaluation forms. If you set \&quot;expand&#x3D;publishHistory\&quot;, then you will be able to get published versions for each corresponding evaluation form. In addition, \&quot;questionGroups\&quot;, the detailed information about evaluation form, is not returned. We will enhance this field in a future release.



Wraps GET /api/v2/quality/forms/evaluations  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageSize: Int = 0 // The total page size requested
let pageNumber: Int = 0 // The page number requested
let sortBy: String = "" // variable name requested to sort by
let nextPage: String = "" // next page token
let previousPage: String = "" // Previous page token
let expand: QualityAPI.Expand_getQualityFormsEvaluations = QualityAPI.Expand_getQualityFormsEvaluations.enummember // If 'expand=publishHistory', then each unpublished evaluation form includes a listing of its published versions
let name: String = "" // Name
let sortOrder: String = "" // Order to sort results, either asc or desc
let evaluationFormType: QualityAPI.EvaluationFormType_getQualityFormsEvaluations = QualityAPI.EvaluationFormType_getQualityFormsEvaluations.enummember // Return only forms of this type.

// Code example
QualityAPI.getQualityFormsEvaluations(pageSize: pageSize, pageNumber: pageNumber, sortBy: sortBy, nextPage: nextPage, previousPage: previousPage, expand: expand, name: name, sortOrder: sortOrder, evaluationFormType: evaluationFormType) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityFormsEvaluations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageSize** | **Int**| The total page size requested | [optional] |
| **pageNumber** | **Int**| The page number requested | [optional] |
| **sortBy** | **String**| variable name requested to sort by | [optional] |
| **nextPage** | **String**| next page token | [optional] |
| **previousPage** | **String**| Previous page token | [optional] |
| **expand** | **String**| If 'expand=publishHistory', then each unpublished evaluation form includes a listing of its published versions | [optional]<br />**Values**: publishhistory ("publishHistory") |
| **name** | **String**| Name | [optional] |
| **sortOrder** | **String**| Order to sort results, either asc or desc | [optional] |
| **evaluationFormType** | **String**| Return only forms of this type. | [optional]<br />**Values**: traditional ("Traditional"), automated ("Automated") |


### Return type

[**EvaluationFormResponseEntityListing**](EvaluationFormResponseEntityListing)


## getQualityFormsEvaluationsBulk



> [EvaluationFormResponseEntityListing](EvaluationFormResponseEntityListing) getQualityFormsEvaluationsBulk(_id, includeLatestVersionFormName)

Retrieve a list of evaluation forms by their ids



Wraps GET /api/v2/quality/forms/evaluations/bulk  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let _id: [String] = [""] // A comma-delimited list of valid evaluation form ids. The maximum number of ids allowed in this list is 100
let includeLatestVersionFormName: Bool = true // Whether to include the name of the form's most recently published version

// Code example
QualityAPI.getQualityFormsEvaluationsBulk(_id: _id, includeLatestVersionFormName: includeLatestVersionFormName) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityFormsEvaluationsBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **_id** | [**[String]**](String)| A comma-delimited list of valid evaluation form ids. The maximum number of ids allowed in this list is 100 | |
| **includeLatestVersionFormName** | **Bool**| Whether to include the name of the form's most recently published version | [optional] |


### Return type

[**EvaluationFormResponseEntityListing**](EvaluationFormResponseEntityListing)


## getQualityFormsEvaluationsBulkContexts



> [[EvaluationFormResponse]](EvaluationFormResponse) getQualityFormsEvaluationsBulkContexts(contextId)

Retrieve a list of the latest published evaluation form versions by context ids



Wraps GET /api/v2/quality/forms/evaluations/bulk/contexts  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let contextId: [String] = [""] // A comma-delimited list of valid evaluation form context ids

// Code example
QualityAPI.getQualityFormsEvaluationsBulkContexts(contextId: contextId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityFormsEvaluationsBulkContexts was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **contextId** | [**[String]**](String)| A comma-delimited list of valid evaluation form context ids | |


### Return type

[**[EvaluationFormResponse]**](EvaluationFormResponse)


## getQualityFormsSurvey



> [SurveyForm](SurveyForm) getQualityFormsSurvey(formId)

Get a survey form



Wraps GET /api/v2/quality/forms/surveys/{formId}  

Requires ALL permissions: 

* quality:surveyForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID

// Code example
QualityAPI.getQualityFormsSurvey(formId: formId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityFormsSurvey was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |


### Return type

[**SurveyForm**](SurveyForm)


## getQualityFormsSurveyVersions



> [SurveyFormEntityListing](SurveyFormEntityListing) getQualityFormsSurveyVersions(formId, pageSize, pageNumber)

Gets all the revisions for a specific survey.



Wraps GET /api/v2/quality/forms/surveys/{formId}/versions  

Requires ALL permissions: 

* quality:surveyForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID
let pageSize: Int = 0 // Page size
let pageNumber: Int = 0 // Page number

// Code example
QualityAPI.getQualityFormsSurveyVersions(formId: formId, pageSize: pageSize, pageNumber: pageNumber) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityFormsSurveyVersions was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |
| **pageSize** | **Int**| Page size | [optional] |
| **pageNumber** | **Int**| Page number | [optional] |


### Return type

[**SurveyFormEntityListing**](SurveyFormEntityListing)


## getQualityFormsSurveys



> [SurveyFormEntityListing](SurveyFormEntityListing) getQualityFormsSurveys(pageSize, pageNumber, sortBy, nextPage, previousPage, expand, name, sortOrder)

Get the list of survey forms. If you set \&quot;expand&#x3D;publishHistory\&quot;, then you will be able to get published versions for each corresponding survey form.



Wraps GET /api/v2/quality/forms/surveys  

Requires ALL permissions: 

* quality:surveyForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageSize: Int = 0 // The total page size requested
let pageNumber: Int = 0 // The page number requested
let sortBy: String = "" // variable name requested to sort by
let nextPage: String = "" // next page token
let previousPage: String = "" // Previous page token
let expand: QualityAPI.Expand_getQualityFormsSurveys = QualityAPI.Expand_getQualityFormsSurveys.enummember // If 'expand=publishHistory', then each unpublished evaluation form includes a listing of its published versions
let name: String = "" // Name
let sortOrder: String = "" // Order to sort results, either asc or desc

// Code example
QualityAPI.getQualityFormsSurveys(pageSize: pageSize, pageNumber: pageNumber, sortBy: sortBy, nextPage: nextPage, previousPage: previousPage, expand: expand, name: name, sortOrder: sortOrder) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityFormsSurveys was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageSize** | **Int**| The total page size requested | [optional] |
| **pageNumber** | **Int**| The page number requested | [optional] |
| **sortBy** | **String**| variable name requested to sort by | [optional] |
| **nextPage** | **String**| next page token | [optional] |
| **previousPage** | **String**| Previous page token | [optional] |
| **expand** | **String**| If 'expand=publishHistory', then each unpublished evaluation form includes a listing of its published versions | [optional]<br />**Values**: publishhistory ("publishHistory") |
| **name** | **String**| Name | [optional] |
| **sortOrder** | **String**| Order to sort results, either asc or desc | [optional] |


### Return type

[**SurveyFormEntityListing**](SurveyFormEntityListing)


## getQualityFormsSurveysBulk



> [SurveyFormEntityListing](SurveyFormEntityListing) getQualityFormsSurveysBulk(_id)

Retrieve a list of survey forms by their ids



Wraps GET /api/v2/quality/forms/surveys/bulk  

Requires ANY permissions: 

* quality:surveyForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let _id: [String] = [""] // A comma-delimited list of valid survey form ids

// Code example
QualityAPI.getQualityFormsSurveysBulk(_id: _id) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityFormsSurveysBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **_id** | [**[String]**](String)| A comma-delimited list of valid survey form ids | |


### Return type

[**SurveyFormEntityListing**](SurveyFormEntityListing)


## getQualityFormsSurveysBulkContexts



> [[SurveyForm]](SurveyForm) getQualityFormsSurveysBulkContexts(contextId, published)

Retrieve a list of the latest form versions by context ids



Wraps GET /api/v2/quality/forms/surveys/bulk/contexts  

Requires ANY permissions: 

* quality:surveyForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let contextId: [String] = [""] // A comma-delimited list of valid survey form context ids. The maximum number of ids allowed in this list is 100.
let published: Bool = true // If true, the latest published version will be included. If false, only the unpublished version will be included.

// Code example
QualityAPI.getQualityFormsSurveysBulkContexts(contextId: contextId, published: published) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityFormsSurveysBulkContexts was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **contextId** | [**[String]**](String)| A comma-delimited list of valid survey form context ids. The maximum number of ids allowed in this list is 100. | |
| **published** | **Bool**| If true, the latest published version will be included. If false, only the unpublished version will be included. | [optional] |


### Return type

[**[SurveyForm]**](SurveyForm)


## getQualityProgramAgentscoringrule



> [AgentScoringRule](AgentScoringRule) getQualityProgramAgentscoringrule(programId, ruleId)

Get an Agent Scoring Rule



Wraps GET /api/v2/quality/programs/{programId}/agentscoringrules/{ruleId}  

Requires ANY permissions: 

* quality:scoringRule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let programId: String = "" // Program ID from Speech and Text Analytics
let ruleId: String = "" // Agent Scoring Rule ID

// Code example
QualityAPI.getQualityProgramAgentscoringrule(programId: programId, ruleId: ruleId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityProgramAgentscoringrule was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **programId** | **String**| Program ID from Speech and Text Analytics | |
| **ruleId** | **String**| Agent Scoring Rule ID | |


### Return type

[**AgentScoringRule**](AgentScoringRule)


## getQualityProgramAgentscoringrules



> [AgentScoringRuleEntityListing](AgentScoringRuleEntityListing) getQualityProgramAgentscoringrules(programId)

Get Agent Scoring Rules for a program



Wraps GET /api/v2/quality/programs/{programId}/agentscoringrules  

Requires ANY permissions: 

* quality:scoringRule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let programId: String = "" // Program ID from Speech and Text Analytics

// Code example
QualityAPI.getQualityProgramAgentscoringrules(programId: programId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityProgramAgentscoringrules was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **programId** | **String**| Program ID from Speech and Text Analytics | |


### Return type

[**AgentScoringRuleEntityListing**](AgentScoringRuleEntityListing)


## getQualityPublishedform



> [EvaluationFormResponse](EvaluationFormResponse) getQualityPublishedform(formId)

Get the published evaluation forms.



Wraps GET /api/v2/quality/publishedforms/{formId}  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID

// Code example
QualityAPI.getQualityPublishedform(formId: formId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityPublishedform was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |


### Return type

[**EvaluationFormResponse**](EvaluationFormResponse)


## getQualityPublishedforms



> [EvaluationFormResponseEntityListing](EvaluationFormResponseEntityListing) getQualityPublishedforms(pageSize, pageNumber, name, onlyLatestPerContext, evaluationFormType)

Get the published evaluation forms.



Wraps GET /api/v2/quality/publishedforms  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageSize: Int = 0 // Page size
let pageNumber: Int = 0 // Page number
let name: String = "" // Name
let onlyLatestPerContext: Bool = true // onlyLatestPerContext
let evaluationFormType: QualityAPI.EvaluationFormType_getQualityPublishedforms = QualityAPI.EvaluationFormType_getQualityPublishedforms.enummember // Return only forms of this type.

// Code example
QualityAPI.getQualityPublishedforms(pageSize: pageSize, pageNumber: pageNumber, name: name, onlyLatestPerContext: onlyLatestPerContext, evaluationFormType: evaluationFormType) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityPublishedforms was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageSize** | **Int**| Page size | [optional] |
| **pageNumber** | **Int**| Page number | [optional] |
| **name** | **String**| Name | [optional] |
| **onlyLatestPerContext** | **Bool**| onlyLatestPerContext | [optional] |
| **evaluationFormType** | **String**| Return only forms of this type. | [optional]<br />**Values**: traditional ("Traditional"), automated ("Automated") |


### Return type

[**EvaluationFormResponseEntityListing**](EvaluationFormResponseEntityListing)


## getQualityPublishedformsEvaluation



> [EvaluationFormResponse](EvaluationFormResponse) getQualityPublishedformsEvaluation(formId)

Get the most recent published version of an evaluation form.



Wraps GET /api/v2/quality/publishedforms/evaluations/{formId}  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID

// Code example
QualityAPI.getQualityPublishedformsEvaluation(formId: formId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityPublishedformsEvaluation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |


### Return type

[**EvaluationFormResponse**](EvaluationFormResponse)


## getQualityPublishedformsEvaluations



> [EvaluationFormResponseEntityListing](EvaluationFormResponseEntityListing) getQualityPublishedformsEvaluations(pageSize, pageNumber, name, onlyLatestPerContext, evaluationFormType)

Get the published evaluation forms.



Wraps GET /api/v2/quality/publishedforms/evaluations  

Requires ANY permissions: 

* quality:evaluationForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageSize: Int = 0 // Page size
let pageNumber: Int = 0 // Page number
let name: String = "" // Name
let onlyLatestPerContext: Bool = true // onlyLatestPerContext
let evaluationFormType: QualityAPI.EvaluationFormType_getQualityPublishedformsEvaluations = QualityAPI.EvaluationFormType_getQualityPublishedformsEvaluations.enummember // Return only forms of this type.

// Code example
QualityAPI.getQualityPublishedformsEvaluations(pageSize: pageSize, pageNumber: pageNumber, name: name, onlyLatestPerContext: onlyLatestPerContext, evaluationFormType: evaluationFormType) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityPublishedformsEvaluations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageSize** | **Int**| Page size | [optional] |
| **pageNumber** | **Int**| Page number | [optional] |
| **name** | **String**| Name | [optional] |
| **onlyLatestPerContext** | **Bool**| onlyLatestPerContext | [optional] |
| **evaluationFormType** | **String**| Return only forms of this type. | [optional]<br />**Values**: traditional ("Traditional"), automated ("Automated") |


### Return type

[**EvaluationFormResponseEntityListing**](EvaluationFormResponseEntityListing)


## getQualityPublishedformsEvaluationsDivisionview



> [EvaluationFormDivisionView](EvaluationFormDivisionView) getQualityPublishedformsEvaluationsDivisionview(evaluationFormId)

Get the most recent published version of an evaluation form across any division.



Wraps GET /api/v2/quality/publishedforms/evaluations/divisionviews/{evaluationFormId}  

Requires ALL permissions: 

* quality:evaluationForm:search

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let evaluationFormId: String = "" // Evaluation Form ID

// Code example
QualityAPI.getQualityPublishedformsEvaluationsDivisionview(evaluationFormId: evaluationFormId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityPublishedformsEvaluationsDivisionview was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **evaluationFormId** | **String**| Evaluation Form ID | |


### Return type

[**EvaluationFormDivisionView**](EvaluationFormDivisionView)


## getQualityPublishedformsEvaluationsDivisionviews



> [EvaluationFormDivisionViewListing](EvaluationFormDivisionViewListing) getQualityPublishedformsEvaluationsDivisionviews(_id, pageSize, pageNumber, name, evaluationFormType, divisionId)

Get the published evaluation forms across any division.



Wraps GET /api/v2/quality/publishedforms/evaluations/divisionviews  

Requires ALL permissions: 

* quality:evaluationForm:search

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let _id: [String] = [""] // A comma-delimited list of valid, published evaluation form ids
let pageSize: Int = 0 // Page size
let pageNumber: Int = 0 // Page number
let name: String = "" // Name
let evaluationFormType: QualityAPI.EvaluationFormType_getQualityPublishedformsEvaluationsDivisionviews = QualityAPI.EvaluationFormType_getQualityPublishedformsEvaluationsDivisionviews.enummember // Return only forms of this type.
let divisionId: String = "" // divisionId

// Code example
QualityAPI.getQualityPublishedformsEvaluationsDivisionviews(_id: _id, pageSize: pageSize, pageNumber: pageNumber, name: name, evaluationFormType: evaluationFormType, divisionId: divisionId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityPublishedformsEvaluationsDivisionviews was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **_id** | [**[String]**](String)| A comma-delimited list of valid, published evaluation form ids | |
| **pageSize** | **Int**| Page size | [optional] |
| **pageNumber** | **Int**| Page number | [optional] |
| **name** | **String**| Name | [optional] |
| **evaluationFormType** | **String**| Return only forms of this type. | [optional]<br />**Values**: traditional ("Traditional"), automated ("Automated") |
| **divisionId** | **String**| divisionId | [optional] |


### Return type

[**EvaluationFormDivisionViewListing**](EvaluationFormDivisionViewListing)


## getQualityPublishedformsSurvey



> [SurveyForm](SurveyForm) getQualityPublishedformsSurvey(formId)

Get the most recent published version of a survey form.



Wraps GET /api/v2/quality/publishedforms/surveys/{formId}  

Requires ALL permissions: 

* quality:surveyForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID

// Code example
QualityAPI.getQualityPublishedformsSurvey(formId: formId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityPublishedformsSurvey was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |


### Return type

[**SurveyForm**](SurveyForm)


## getQualityPublishedformsSurveys



> [SurveyFormEntityListing](SurveyFormEntityListing) getQualityPublishedformsSurveys(pageSize, pageNumber, name, onlyLatestEnabledPerContext)

Get the published survey forms.



Wraps GET /api/v2/quality/publishedforms/surveys  

Requires ALL permissions: 

* quality:surveyForm:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageSize: Int = 0 // Page size
let pageNumber: Int = 0 // Page number
let name: String = "" // Name
let onlyLatestEnabledPerContext: Bool = true // onlyLatestEnabledPerContext

// Code example
QualityAPI.getQualityPublishedformsSurveys(pageSize: pageSize, pageNumber: pageNumber, name: name, onlyLatestEnabledPerContext: onlyLatestEnabledPerContext) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityPublishedformsSurveys was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageSize** | **Int**| Page size | [optional] |
| **pageNumber** | **Int**| Page number | [optional] |
| **name** | **String**| Name | [optional] |
| **onlyLatestEnabledPerContext** | **Bool**| onlyLatestEnabledPerContext | [optional] |


### Return type

[**SurveyFormEntityListing**](SurveyFormEntityListing)


## getQualityPublishedformsSurveysDivisionview



> [SurveyFormDivisionView](SurveyFormDivisionView) getQualityPublishedformsSurveysDivisionview(surveyFormId)

Get the most recent published version of an enabled survey form across any division.



Wraps GET /api/v2/quality/publishedforms/surveys/divisionviews/{surveyFormId}  

Requires ALL permissions: 

* quality:surveyForm:search

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let surveyFormId: String = "" // Survey Form ID

// Code example
QualityAPI.getQualityPublishedformsSurveysDivisionview(surveyFormId: surveyFormId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityPublishedformsSurveysDivisionview was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **surveyFormId** | **String**| Survey Form ID | |


### Return type

[**SurveyFormDivisionView**](SurveyFormDivisionView)


## getQualityPublishedformsSurveysDivisionviews



> [SurveyFormDivisionViewListing](SurveyFormDivisionViewListing) getQualityPublishedformsSurveysDivisionviews(_id, pageSize, pageNumber, name, divisionId)

Get the published and enabled survey forms across any division.



Wraps GET /api/v2/quality/publishedforms/surveys/divisionviews  

Requires ALL permissions: 

* quality:surveyForm:search

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let _id: [String] = [""] // A comma-delimited list of valid, published evaluation form ids
let pageSize: Int = 0 // Page size
let pageNumber: Int = 0 // Page number
let name: String = "" // Name
let divisionId: String = "" // divisionId

// Code example
QualityAPI.getQualityPublishedformsSurveysDivisionviews(_id: _id, pageSize: pageSize, pageNumber: pageNumber, name: name, divisionId: divisionId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualityPublishedformsSurveysDivisionviews was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **_id** | [**[String]**](String)| A comma-delimited list of valid, published evaluation form ids | |
| **pageSize** | **Int**| Page size | [optional] |
| **pageNumber** | **Int**| Page number | [optional] |
| **name** | **String**| Name | [optional] |
| **divisionId** | **String**| divisionId | [optional] |


### Return type

[**SurveyFormDivisionViewListing**](SurveyFormDivisionViewListing)


## getQualitySurvey



> [Survey](Survey) getQualitySurvey(surveyId)

Get a survey for a conversation



Wraps GET /api/v2/quality/surveys/{surveyId}  

Requires ANY permissions: 

* quality:survey:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let surveyId: String = "" // surveyId

// Code example
QualityAPI.getQualitySurvey(surveyId: surveyId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualitySurvey was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **surveyId** | **String**| surveyId | |


### Return type

[**Survey**](Survey)


## getQualitySurveysScorable



> [ScorableSurvey](ScorableSurvey) getQualitySurveysScorable(customerSurveyUrl)

Get a survey as an end-customer, for the purposes of scoring it.



Wraps GET /api/v2/quality/surveys/scorable  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let customerSurveyUrl: String = "" // customerSurveyUrl

// Code example
QualityAPI.getQualitySurveysScorable(customerSurveyUrl: customerSurveyUrl) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.getQualitySurveysScorable was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerSurveyUrl** | **String**| customerSurveyUrl | |


### Return type

[**ScorableSurvey**](ScorableSurvey)


## patchQualityFormsSurvey



> [SurveyForm](SurveyForm) patchQualityFormsSurvey(formId, body)

Disable a particular version of a survey form and invalidates any invitations that have already been sent to customers using this version of the form.



Wraps PATCH /api/v2/quality/forms/surveys/{formId}  

Requires ALL permissions: 

* quality:surveyForm:disable

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID
let body: SurveyForm = new SurveyForm(...) // Survey form

// Code example
QualityAPI.patchQualityFormsSurvey(formId: formId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.patchQualityFormsSurvey was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |
| **body** | [**SurveyForm**](SurveyForm)| Survey form | |


### Return type

[**SurveyForm**](SurveyForm)


## postAnalyticsEvaluationsAggregatesJobs



> [AsyncQueryResponse](AsyncQueryResponse) postAnalyticsEvaluationsAggregatesJobs(body)

Query for evaluation aggregates asynchronously



Wraps POST /api/v2/analytics/evaluations/aggregates/jobs  

Requires ANY permissions: 

* analytics:evaluationAggregate:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: EvaluationAsyncAggregationQuery = new EvaluationAsyncAggregationQuery(...) // query

// Code example
QualityAPI.postAnalyticsEvaluationsAggregatesJobs(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postAnalyticsEvaluationsAggregatesJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**EvaluationAsyncAggregationQuery**](EvaluationAsyncAggregationQuery)| query | |


### Return type

[**AsyncQueryResponse**](AsyncQueryResponse)


## postAnalyticsEvaluationsAggregatesQuery



> [EvaluationAggregateQueryResponse](EvaluationAggregateQueryResponse) postAnalyticsEvaluationsAggregatesQuery(body)

Query for evaluation aggregates



Wraps POST /api/v2/analytics/evaluations/aggregates/query  

Requires ANY permissions: 

* analytics:evaluationAggregate:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: EvaluationAggregationQuery = new EvaluationAggregationQuery(...) // query

// Code example
QualityAPI.postAnalyticsEvaluationsAggregatesQuery(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postAnalyticsEvaluationsAggregatesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**EvaluationAggregationQuery**](EvaluationAggregationQuery)| query | |


### Return type

[**EvaluationAggregateQueryResponse**](EvaluationAggregateQueryResponse)


## postAnalyticsSurveysAggregatesJobs



> [AsyncQueryResponse](AsyncQueryResponse) postAnalyticsSurveysAggregatesJobs(body)

Query for survey aggregates asynchronously



Wraps POST /api/v2/analytics/surveys/aggregates/jobs  

Requires ANY permissions: 

* analytics:surveyAggregate:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: SurveyAsyncAggregationQuery = new SurveyAsyncAggregationQuery(...) // query

// Code example
QualityAPI.postAnalyticsSurveysAggregatesJobs(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postAnalyticsSurveysAggregatesJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**SurveyAsyncAggregationQuery**](SurveyAsyncAggregationQuery)| query | |


### Return type

[**AsyncQueryResponse**](AsyncQueryResponse)


## postAnalyticsSurveysAggregatesQuery



> [SurveyAggregateQueryResponse](SurveyAggregateQueryResponse) postAnalyticsSurveysAggregatesQuery(body)

Query for survey aggregates



Wraps POST /api/v2/analytics/surveys/aggregates/query  

Requires ANY permissions: 

* analytics:surveyAggregate:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: SurveyAggregationQuery = new SurveyAggregationQuery(...) // query

// Code example
QualityAPI.postAnalyticsSurveysAggregatesQuery(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postAnalyticsSurveysAggregatesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**SurveyAggregationQuery**](SurveyAggregationQuery)| query | |


### Return type

[**SurveyAggregateQueryResponse**](SurveyAggregateQueryResponse)


## postQualityCalibrations



> [Calibration](Calibration) postQualityCalibrations(body, expand)

Create a calibration



Wraps POST /api/v2/quality/calibrations  

Requires ANY permissions: 

* quality:calibration:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: CalibrationCreate = new CalibrationCreate(...) // calibration
let expand: String = "" // calibratorId

// Code example
QualityAPI.postQualityCalibrations(body: body, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityCalibrations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**CalibrationCreate**](CalibrationCreate)| calibration | |
| **expand** | **String**| calibratorId | [optional] |


### Return type

[**Calibration**](Calibration)


## postQualityConversationEvaluations



> [Evaluation](Evaluation) postQualityConversationEvaluations(conversationId, body, idempotencyKey, expand)

Create an evaluation



Wraps POST /api/v2/quality/conversations/{conversationId}/evaluations  

Requires ANY permissions: 

* quality:evaluation:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let conversationId: String = "" // conversationId
let body: EvaluationCreateBody = new EvaluationCreateBody(...) // evaluation
let idempotencyKey: String = "" // Idempotency key for request deduplication
let expand: String = "" // evaluatorId

// Code example
QualityAPI.postQualityConversationEvaluations(conversationId: conversationId, body: body, idempotencyKey: idempotencyKey, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityConversationEvaluations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **conversationId** | **String**| conversationId | |
| **body** | [**EvaluationCreateBody**](EvaluationCreateBody)| evaluation | |
| **idempotencyKey** | **String**| Idempotency key for request deduplication | [optional] |
| **expand** | **String**| evaluatorId | [optional] |


### Return type

[**Evaluation**](Evaluation)


## postQualityConversationsAuditsQuery



> [QualityAuditQueryExecutionStatusResponse](QualityAuditQueryExecutionStatusResponse) postQualityConversationsAuditsQuery(body)

Create audit query execution



Wraps POST /api/v2/quality/conversations/audits/query  

Requires ALL permissions: 

* audits:interactionDetails:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: QMAuditQueryRequest = new QMAuditQueryRequest(...) // query

// Code example
QualityAPI.postQualityConversationsAuditsQuery(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityConversationsAuditsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**QMAuditQueryRequest**](QMAuditQueryRequest)| query | |


### Return type

[**QualityAuditQueryExecutionStatusResponse**](QualityAuditQueryExecutionStatusResponse)


## postQualityEvaluationsAggregatesQueryMe



> [EvaluationAggregateQueryResponse](EvaluationAggregateQueryResponse) postQualityEvaluationsAggregatesQueryMe(body)

Query for evaluation aggregates for the current user



Wraps POST /api/v2/quality/evaluations/aggregates/query/me  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: EvaluationAggregationQueryMe = new EvaluationAggregationQueryMe(...) // query

// Code example
QualityAPI.postQualityEvaluationsAggregatesQueryMe(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityEvaluationsAggregatesQueryMe was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**EvaluationAggregationQueryMe**](EvaluationAggregationQueryMe)| query | |


### Return type

[**EvaluationAggregateQueryResponse**](EvaluationAggregateQueryResponse)


## postQualityEvaluationsScoring



> [EvaluationScoringSet](EvaluationScoringSet) postQualityEvaluationsScoring(body)

Score evaluation



Wraps POST /api/v2/quality/evaluations/scoring  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: EvaluationFormAndScoringSet = new EvaluationFormAndScoringSet(...) // evaluationAndScoringSet

// Code example
QualityAPI.postQualityEvaluationsScoring(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityEvaluationsScoring was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**EvaluationFormAndScoringSet**](EvaluationFormAndScoringSet)| evaluationAndScoringSet | |


### Return type

[**EvaluationScoringSet**](EvaluationScoringSet)


## postQualityEvaluationsSearch



> [EvaluationSearchResponse](EvaluationSearchResponse) postQualityEvaluationsSearch(body)

Search evaluations based along specified criteria

Search Rules: 1. Time Range    - Time Range: Max 3 months (required) 2. Question Group Level Query: Use at least one field containing &#39;questionGroup&#39; in name + exactly one questionGroupId 3. Question Level Query: Use at least one field containing &#39;question&#39; in name + exactly one questionId 4. Mixed Queries: questionId alone is sufficient 5. Search Logic:    - Multiple criteria: AND operation    - Multiple values per criterion: OR operation    EXAMPLE: (agentId₁ OR agentId₂) AND (evaluatorId₁ OR evaluatorId₂) 5. Aggregations:    - Omit or set pageSize &#x3D; 0    - Choose: multiple aggregations OR single aggregation with multiple sub-aggregations    - To aggregate against question fields, one must query by either a questionId OR a single top level TERM questionId aggregation AND query by a single formID or questionGroupId, or list of questionIds    - To aggregate against question group fields, one must query either a questionId/questionGroupId OR a single top level TERM questionGroupId aggregation AND query by a single formID or list of questionGroupIds 



Wraps POST /api/v2/quality/evaluations/search  

Requires ANY permissions: 

* quality:evaluation:searchAny

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: EvaluationSearchRequestDTO = new EvaluationSearchRequestDTO(...) // Evaluation search request

// Code example
QualityAPI.postQualityEvaluationsSearch(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityEvaluationsSearch was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**EvaluationSearchRequestDTO**](EvaluationSearchRequestDTO)| Evaluation search request | |


### Return type

[**EvaluationSearchResponse**](EvaluationSearchResponse)


## postQualityForms



> [EvaluationFormResponse](EvaluationFormResponse) postQualityForms(body)

Create an evaluation form.



Wraps POST /api/v2/quality/forms  

Requires ANY permissions: 

* quality:evaluationForm:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: EvaluationForm = new EvaluationForm(...) // Evaluation form

// Code example
QualityAPI.postQualityForms(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityForms was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**EvaluationForm**](EvaluationForm)| Evaluation form | |


### Return type

[**EvaluationFormResponse**](EvaluationFormResponse)


## postQualityFormsEvaluations



> [EvaluationFormResponse](EvaluationFormResponse) postQualityFormsEvaluations(body)

Create an evaluation form.



Wraps POST /api/v2/quality/forms/evaluations  

Requires ANY permissions: 

* quality:evaluationForm:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: EvaluationForm = new EvaluationForm(...) // Evaluation form

// Code example
QualityAPI.postQualityFormsEvaluations(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityFormsEvaluations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**EvaluationForm**](EvaluationForm)| Evaluation form | |


### Return type

[**EvaluationFormResponse**](EvaluationFormResponse)


## postQualityFormsSurveys



> [SurveyForm](SurveyForm) postQualityFormsSurveys(body)

Create a survey form.



Wraps POST /api/v2/quality/forms/surveys  

Requires ALL permissions: 

* quality:surveyForm:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: SurveyForm = new SurveyForm(...) // Survey form

// Code example
QualityAPI.postQualityFormsSurveys(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityFormsSurveys was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**SurveyForm**](SurveyForm)| Survey form | |


### Return type

[**SurveyForm**](SurveyForm)


## postQualityProgramAgentscoringrules



> [AgentScoringRule](AgentScoringRule) postQualityProgramAgentscoringrules(programId, body)

Create an Agent Scoring Rule

Creates a new Agent Scoring Rule for AI-powered automated evaluation of agent interactions. The rule defines how interactions should be selected and evaluated using the specified evaluation form.



Wraps POST /api/v2/quality/programs/{programId}/agentscoringrules  

Requires ANY permissions: 

* quality:scoringRule:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let programId: String = "" // Program ID from Speech and Text Analytics
let body: AgentScoringRule = new AgentScoringRule(...) // Agent Scoring Rule

// Code example
QualityAPI.postQualityProgramAgentscoringrules(programId: programId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityProgramAgentscoringrules was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **programId** | **String**| Program ID from Speech and Text Analytics | |
| **body** | [**AgentScoringRule**](AgentScoringRule)| Agent Scoring Rule | |


### Return type

[**AgentScoringRule**](AgentScoringRule)


## postQualityPublishedforms



> [EvaluationFormResponse](EvaluationFormResponse) postQualityPublishedforms(body)

Publish an evaluation form.



Wraps POST /api/v2/quality/publishedforms  

Requires ANY permissions: 

* quality:evaluationForm:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: PublishForm = new PublishForm(...) // Publish request containing id of form to publish

// Code example
QualityAPI.postQualityPublishedforms(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityPublishedforms was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**PublishForm**](PublishForm)| Publish request containing id of form to publish | |


### Return type

[**EvaluationFormResponse**](EvaluationFormResponse)


## postQualityPublishedformsEvaluations



> [EvaluationFormResponse](EvaluationFormResponse) postQualityPublishedformsEvaluations(body)

Publish an evaluation form.



Wraps POST /api/v2/quality/publishedforms/evaluations  

Requires ANY permissions: 

* quality:evaluationForm:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: PublishForm = new PublishForm(...) // Publish request containing id of form to publish

// Code example
QualityAPI.postQualityPublishedformsEvaluations(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityPublishedformsEvaluations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**PublishForm**](PublishForm)| Publish request containing id of form to publish | |


### Return type

[**EvaluationFormResponse**](EvaluationFormResponse)


## postQualityPublishedformsSurveys



> [SurveyForm](SurveyForm) postQualityPublishedformsSurveys(body)

Publish a survey form.



Wraps POST /api/v2/quality/publishedforms/surveys  

Requires ALL permissions: 

* quality:surveyForm:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: PublishForm = new PublishForm(...) // Survey form

// Code example
QualityAPI.postQualityPublishedformsSurveys(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualityPublishedformsSurveys was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**PublishForm**](PublishForm)| Survey form | |


### Return type

[**SurveyForm**](SurveyForm)


## postQualitySurveys



> [CreateSurveyResponse](CreateSurveyResponse) postQualitySurveys(body)

Create a survey for a conversation



Wraps POST /api/v2/quality/surveys  

Requires ANY permissions: 

* quality:survey:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: CreateSurveyRequest = new CreateSurveyRequest(...) // Survey creation request

// Code example
QualityAPI.postQualitySurveys(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualitySurveys was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**CreateSurveyRequest**](CreateSurveyRequest)| Survey creation request | |


### Return type

[**CreateSurveyResponse**](CreateSurveyResponse)


## postQualitySurveysScoring



> [SurveyScoringSet](SurveyScoringSet) postQualitySurveysScoring(body)

Score survey



Wraps POST /api/v2/quality/surveys/scoring  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: SurveyFormAndScoringSet = new SurveyFormAndScoringSet(...) // surveyAndScoringSet

// Code example
QualityAPI.postQualitySurveysScoring(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.postQualitySurveysScoring was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**SurveyFormAndScoringSet**](SurveyFormAndScoringSet)| surveyAndScoringSet | |


### Return type

[**SurveyScoringSet**](SurveyScoringSet)


## putQualityCalibration



> [Calibration](Calibration) putQualityCalibration(calibrationId, body)

Update a calibration to the specified calibration via PUT.  Editable fields include: evaluators, expertEvaluator, and scoringIndex



Wraps PUT /api/v2/quality/calibrations/{calibrationId}  

Requires ANY permissions: 

* quality:calibration:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let calibrationId: String = "" // Calibration ID
let body: Calibration = new Calibration(...) // Calibration

// Code example
QualityAPI.putQualityCalibration(calibrationId: calibrationId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.putQualityCalibration was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **calibrationId** | **String**| Calibration ID | |
| **body** | [**Calibration**](Calibration)| Calibration | |


### Return type

[**Calibration**](Calibration)


## putQualityConversationEvaluation



> [EvaluationResponse](EvaluationResponse) putQualityConversationEvaluation(conversationId, evaluationId, body, expand)

Update an evaluation

The quality:evaluation:edit permission allows modification of most fields, while the quality:evaluation:editScore permission allows an evaluator to change just the question scores, and the quality:evaluation:editAgentSignoff permission allows an agent to change the agent comments and sign off on the evaluation. authorizedActions is not returned for this PUT request, and is only returned for GET requests to this endpoint.



Wraps PUT /api/v2/quality/conversations/{conversationId}/evaluations/{evaluationId}  

Requires ANY permissions: 

* quality:evaluation:edit
* quality:evaluation:editScore
* quality:evaluation:editAgentSignoff

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let conversationId: String = "" // conversationId
let evaluationId: String = "" // evaluationId
let body: Evaluation = new Evaluation(...) // evaluation
let expand: String = "" // evaluatorId, evaluationForm, assignee, evaluator

// Code example
QualityAPI.putQualityConversationEvaluation(conversationId: conversationId, evaluationId: evaluationId, body: body, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.putQualityConversationEvaluation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **conversationId** | **String**| conversationId | |
| **evaluationId** | **String**| evaluationId | |
| **body** | [**Evaluation**](Evaluation)| evaluation | |
| **expand** | **String**| evaluatorId, evaluationForm, assignee, evaluator | [optional] |


### Return type

[**EvaluationResponse**](EvaluationResponse)


## putQualityForm



> [EvaluationFormResponse](EvaluationFormResponse) putQualityForm(formId, body)

Update an evaluation form.



Wraps PUT /api/v2/quality/forms/{formId}  

Requires ANY permissions: 

* quality:evaluationForm:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID
let body: EvaluationForm = new EvaluationForm(...) // Evaluation form

// Code example
QualityAPI.putQualityForm(formId: formId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.putQualityForm was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |
| **body** | [**EvaluationForm**](EvaluationForm)| Evaluation form | |


### Return type

[**EvaluationFormResponse**](EvaluationFormResponse)


## putQualityFormsEvaluation



> [EvaluationFormResponse](EvaluationFormResponse) putQualityFormsEvaluation(formId, body)

Update an evaluation form.



Wraps PUT /api/v2/quality/forms/evaluations/{formId}  

Requires ANY permissions: 

* quality:evaluationForm:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID
let body: EvaluationForm = new EvaluationForm(...) // Evaluation form

// Code example
QualityAPI.putQualityFormsEvaluation(formId: formId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.putQualityFormsEvaluation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |
| **body** | [**EvaluationForm**](EvaluationForm)| Evaluation form | |


### Return type

[**EvaluationFormResponse**](EvaluationFormResponse)


## putQualityFormsEvaluationAiscoringSettings



> [AiScoringSettings](AiScoringSettings) putQualityFormsEvaluationAiscoringSettings(formId, body)

Update the AI Scoring settings of an evaluation form.



Wraps PUT /api/v2/quality/forms/evaluations/{formId}/aiscoring/settings  

Requires ANY permissions: 

* quality:evaluationForm:aiScoringEdit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID
let body: AiScoringSettings = new AiScoringSettings(...) // AI Scoring Settings

// Code example
QualityAPI.putQualityFormsEvaluationAiscoringSettings(formId: formId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.putQualityFormsEvaluationAiscoringSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |
| **body** | [**AiScoringSettings**](AiScoringSettings)| AI Scoring Settings | |


### Return type

[**AiScoringSettings**](AiScoringSettings)


## putQualityFormsSurvey



> [SurveyForm](SurveyForm) putQualityFormsSurvey(formId, body)

Update a survey form.



Wraps PUT /api/v2/quality/forms/surveys/{formId}  

Requires ALL permissions: 

* quality:surveyForm:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let formId: String = "" // Form ID
let body: SurveyForm = new SurveyForm(...) // Survey form

// Code example
QualityAPI.putQualityFormsSurvey(formId: formId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.putQualityFormsSurvey was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **formId** | **String**| Form ID | |
| **body** | [**SurveyForm**](SurveyForm)| Survey form | |


### Return type

[**SurveyForm**](SurveyForm)


## putQualityProgramAgentscoringrule



> [AgentScoringRule](AgentScoringRule) putQualityProgramAgentscoringrule(programId, ruleId, body)

Update an Agent Scoring Rule



Wraps PUT /api/v2/quality/programs/{programId}/agentscoringrules/{ruleId}  

Requires ANY permissions: 

* quality:scoringRule:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let programId: String = "" // Program ID from Speech and Text Analytics
let ruleId: String = "" // Agent Scoring Rule ID
let body: AgentScoringRule = new AgentScoringRule(...) // Agent Scoring Rule

// Code example
QualityAPI.putQualityProgramAgentscoringrule(programId: programId, ruleId: ruleId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.putQualityProgramAgentscoringrule was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **programId** | **String**| Program ID from Speech and Text Analytics | |
| **ruleId** | **String**| Agent Scoring Rule ID | |
| **body** | [**AgentScoringRule**](AgentScoringRule)| Agent Scoring Rule | |


### Return type

[**AgentScoringRule**](AgentScoringRule)


## putQualitySurveysScorable



> [ScorableSurvey](ScorableSurvey) putQualitySurveysScorable(customerSurveyUrl, body)

Update a survey as an end-customer, for the purposes of scoring it.



Wraps PUT /api/v2/quality/surveys/scorable  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let customerSurveyUrl: String = "" // customerSurveyUrl
let body: ScorableSurvey = new ScorableSurvey(...) // survey

// Code example
QualityAPI.putQualitySurveysScorable(customerSurveyUrl: customerSurveyUrl, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("QualityAPI.putQualitySurveysScorable was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **customerSurveyUrl** | **String**| customerSurveyUrl | |
| **body** | [**ScorableSurvey**](ScorableSurvey)| survey | |


### Return type

[**ScorableSurvey**](ScorableSurvey)


_PureCloudPlatformClientV2@210.1.0_

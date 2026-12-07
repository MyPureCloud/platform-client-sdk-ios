# ReprocessJobResponse

## ReprocessJobResponse

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
| **_id** | **String** | The globally unique identifier for the object. | [optional] |
| **name** | **String** |  | [optional] |
| **_description** | **String** | The description of the job. | [optional] |
| **dateStart** | [**Date**](Date) | The date from which the reprocessing should begin. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | |
| **dateEnd** | [**Date**](Date) | The date at which the reprocessing should end. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | |
| **mediaTypes** | **[String]** | Media types used to filter interactions. | |
| **programs** | **[String]** | The mapped programs to be included in the job. | |
| **dialects** | **[String]** | Language dialects used to filter interactions. | [optional] |
| **createdBy** | [**AddressableEntityRef**](AddressableEntityRef) | The user who created the job. | |
| **dateCreated** | [**Date**](Date) | The date the job was created. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | |
| **jobStatus** | **String** | The status of the job. | |
| **queueOrder** | **Int** | The position of the job in the queued jobs. | [optional] |
| **processedInteractionsCount** | **Int** | The amount of interactions successfully reprocessed. | |
| **failedInteractionsCount** | **Int** | The amount of failed interactions. | |
| **totalInteractionsCount** | **Int** | The amount of interactions in the job. | [optional] |
| **selfUri** | **String** | The URI for this object | [optional] |



_PureCloudPlatformClientV2@210.0.0_

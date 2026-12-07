# CreateReprocessJobRequest

## CreateReprocessJobRequest

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
| **name** | **String** | The name given for the job. | |
| **_description** | **String** | The description of the job. | [optional] |
| **dateStart** | [**Date**](Date) | The start date for the search criteria. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | |
| **dateEnd** | [**Date**](Date) | The end date for the search criteria. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | |
| **programs** | **[String]** | A list of program IDs to filter conversations by. | |
| **mediaTypes** | **[String]** | The types of conversations to reprocess. | |
| **dialects** | **[String]** | The dialects to filter by the conversations. | [optional] |



_PureCloudPlatformClientV2@210.0.0_

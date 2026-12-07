# SentimentItem

## SentimentItem

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
| **transcriptId** | **String** | The ID of the transcript the phrase belongs to | [optional] |
| **duration** | [**SentimentItemDuration**](SentimentItemDuration) | The duration of the phrase | [optional] |
| **score** | **Double** | The sentiment score of the phrase | [optional] |
| **phrase** | **String** | The phrase text | [optional] |
| **startTimeMs** | **Int64** | The start time of the phrase in milliseconds | [optional] |
| **offset** | [**SentimentItemOffset**](SentimentItemOffset) | The offset of the phrase within the transcript | [optional] |
| **type** | **String** | The part of the email the phrase belongs to. Only set for email interactions, null otherwise | [optional] |



_PureCloudPlatformClientV2@210.0.0_

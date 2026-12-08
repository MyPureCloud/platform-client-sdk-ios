# ConversationContentSurvey

## ConversationContentSurvey
Survey invite content directing the customer to a Quality Management survey.

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
| **surveyId** | **String** | Unique identifier of the survey instance created by Quality Management. | |
| **surveyFormId** | **String** | Identifier of the published survey form version pinned to this survey, used to fetch the form from Composer. | |
| **dateExpires** | [**Date**](Date) | Time at which the survey closes. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | |
| **invitationTitle** | **String** | Invitation headline, mapped to the native card title. | |
| **invitationButtonText** | **String** | Call-to-action label for the survey button. | |
| **invitationMedia** | [**ConversationContentAttachment**](ConversationContentAttachment) | Invitation header image, where the channel supports one. | [optional] |



_PureCloudPlatformClientV2@210.1.0_

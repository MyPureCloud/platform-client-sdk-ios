# EffortScoreResponse

## EffortScoreResponse
Effort score data

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
| **effortScore** | **Int** | Average effort score for the filtered window | [optional] |
| **change** | [**EffortScoreChange**](EffortScoreChange) | Comparison of the current effort score against the prior window | [optional] |
| **conversationCount** | **Int** | Conversation count after filters are applied | [optional] |
| **customerCount** | **Int** | Distinct customer count after filters are applied | [optional] |
| **customerBandRatio** | **Double** | Percentage (0-100) of customers in the filtered band relative to all customers for the time range | [optional] |
| **bands** | [**EffortScoreBands**](EffortScoreBands) | Effort score band cutoffs for the org | [optional] |
| **trends** | [**EffortScoreTrends**](EffortScoreTrends) | Per-day effort score trends for the filtered window | [optional] |
| **contributors** | [**EffortScoreContributors**](EffortScoreContributors) | Effort driver contribution percentages that sum to 100 | [optional] |
| **dateWindowStart** | [**Date**](Date) | Inclusive start date of the filtered window. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | [optional] |
| **dateWindowEnd** | [**Date**](Date) | Inclusive end date of the filtered window. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | [optional] |
| **topFlowsByConversation** | [**EffortScoreTopFlows**](EffortScoreTopFlows) | Top flows for the filtered window ranked by distinct conversations | [optional] |
| **topFlowsByCustomer** | [**EffortScoreTopFlows**](EffortScoreTopFlows) | Top flows for the filtered window ranked by distinct customers | [optional] |



_PureCloudPlatformClientV2@210.0.0_

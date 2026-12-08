# EffortScoreTopFlows

## EffortScoreTopFlows
Top flows for the filtered window, grouped by panel

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
| **digital** | [**[EffortScoreFlow]**]([EffortScoreFlow]) | Top digital flows, ordered by descending count. Empty when the panel has no qualifying flows; null only if the backend omitted the panel | [optional] |
| **voice** | [**[EffortScoreFlow]**]([EffortScoreFlow]) | Top voice flows, ordered by descending count. Empty when the panel has no qualifying flows; null only if the backend omitted the panel | [optional] |
| **digitalBot** | [**[EffortScoreFlow]**]([EffortScoreFlow]) | Top digital bot flows, ordered by descending count. Empty when the panel has no qualifying flows; null only if the backend omitted the panel | [optional] |
| **meta** | [**EffortScoreTopFlowsMeta**](EffortScoreTopFlowsMeta) | Limits applied to this ranking. Not a panel - do not iterate it as one | [optional] |



_PureCloudPlatformClientV2@210.1.0_

# CampaignDiagnosticCurrentState

## CampaignDiagnosticCurrentState

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
| **campaign** | [**AddressableEntityRef**](AddressableEntityRef) | The campaign for which this is the current diagnostic state | [optional] |
| **date** | [**Date**](Date) | The timestamp when this state was captured. Date time is represented as an ISO-8601 string. For example: yyyy-MM-ddTHH:mm:ss[.mmm]Z | [optional] |
| **division** | [**AddressableEntityRef**](AddressableEntityRef) | The division this campaign belongs to | [optional] |
| **campaignStatus** | **String** | The current status of the campaign | [optional] |
| **dialingMode** | **String** | The dialing mode of the campaign | [optional] |
| **alwaysRunning** | **Bool** | Whether this campaign is set to always run | [optional] |
| **configuredAbandonRate** | **Double** | The configured abandon rate for this campaign | [optional] |
| **inSchedule** | **Bool** | Whether the campaign is executed by Schedule | [optional] |
| **inSequence** | **Bool** | Whether the campaign is part of a sequence | [optional] |
| **waitingForAgents** | **Bool** | Whether the campaign is waiting for agents | [optional] |
| **waitingForContacts** | **Bool** | Whether the campaign is waiting for contacts | [optional] |
| **waitingForLines** | **Bool** | Whether the campaign is waiting for lines | [optional] |
| **warnThresholdCPS** | **Bool** | Whether the campaign is at the warning threshold for calls per second | [optional] |
| **warnMaxCallsPerAgentAlarm** | **Bool** | Whether the campaign triggered the max calls per agent alarm | [optional] |
| **configuredCallsPerAgent** | **Double** | The configured calls per agent for this campaign | [optional] |
| **sharedList** | **Bool** | Whether the contact list is shared across campaigns | [optional] |
| **operationalAlert** | **Bool** | Operational alert for this campaign is ON | [optional] |
| **configurationAlert** | **Bool** | Configuration alert for this campaign is ON | [optional] |
| **relativeWeight** | **Int** | Relative weight of this campaign in dynamic line balancing | [optional] |
| **outboundLineCount** | **Int** | The number of outbound lines to be concurrently dialed | [optional] |
| **validationReport** | [**CampaignDiagnosticValidationReport**](CampaignDiagnosticValidationReport) | Structured validation results categorized into informational messages, operational alerts, and configuration alerts | [optional] |



_PureCloudPlatformClientV2@210.0.0_

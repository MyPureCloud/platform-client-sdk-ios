# AddAdherenceAdjustmentAdminRequest

## AddAdherenceAdjustmentAdminRequest

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
| **reasonCodeId** | **String** | The ID of the reason code for this adherence adjustment | |
| **startDate** | [**Date**](Date) | The start timestamp of the adherence adjustment in ISO-8601 format | |
| **lengthMinutes** | **Int** | The length of the adherence adjustment in minutes | |
| **submitterNotes** | **String** | Notes provided by the submitter for this adherence adjustment | [optional] |
| **status** | **String** | The status for the adherence adjustment. Defaults to Pending if not specified. Requires the wfm:adherenceAdjustments:edit permission to set to any value besides Pending | [optional] |



_PureCloudPlatformClientV2@210.1.0_

# BuQueryAdherenceAdjustmentsRequest

## BuQueryAdherenceAdjustmentsRequest

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
| **startDate** | [**Date**](Date) | The start timestamp of the range to query in ISO-8601 format | |
| **endDate** | [**Date**](Date) | The end timestamp of the range to query in ISO-8601 format | |
| **reasonCodeIds** | **[String]** | A filter for the reason codes to include. Leave empty or omit entirely for all reason codes | [optional] |
| **statuses** | **[String]** | A filter for which adherence adjustment statuses to include. Leave empty or omit entirely for all statuses | [optional] |
| **submitterIds** | **[String]** | A filter for the IDs of the users who submitted the adherence adjustments. Leave empty or omit entirely for all submitters | [optional] |
| **userIds** | **[String]** | A filter for which users within the business unit to query. Leave empty or omit entirely for all users | [optional] |
| **managementUnitIds** | **[String]** | A filter for which management units to query. Leave empty or omit entirely for all management units in the business unit | [optional] |



_PureCloudPlatformClientV2@210.1.0_

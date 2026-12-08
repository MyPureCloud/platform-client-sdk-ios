# OpportunityScheduleChangeConstraintEvaluation

## OpportunityScheduleChangeConstraintEvaluation

## Properties

|Name | Type | Description | Notes|
|------------ | ------------- | ------------- | -------------|
| **evaluationState** | **String** | Whether the rule was applied. Evaluated means a rule applied and has an outcome. Missing means the business unit mode is on but no rule is configured for the agent&#39;s work plan, so there is no outcome and the missing association behavior applies | |
| **missingAssociationBehavior** | **String** | How the business unit handles an agent whose work plan has no rule. Present only when the evaluation state is Missing | [optional] |
| **outcome** | **String** | The result of the evaluation. Present only when the evaluation state is Evaluated | [optional] |



_PureCloudPlatformClientV2@210.1.0_

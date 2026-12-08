# WorkforceManagementAPI

All URIs are relative to *https://api.mypurecloud.com*

| Method | Description |
| ------------- | ------------- |
| [**deleteWorkforcemanagementAdherenceAdjustment**](WorkforceManagementAPI#deleteWorkforcemanagementAdherenceAdjustment) | Delete an adherence adjustment for the current user |
| [**deleteWorkforcemanagementAgentAdherenceAdjustment**](WorkforceManagementAPI#deleteWorkforcemanagementAgentAdherenceAdjustment) | Delete an adherence adjustment for the requested agent |
| [**deleteWorkforcemanagementBusinessunit**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunit) | Delete business unit |
| [**deleteWorkforcemanagementBusinessunitActivitycode**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitActivitycode) | Deletes an activity code |
| [**deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk) | Delete adherence adjustments in bulk for a business unit |
| [**deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode) | Delete an adherence adjustment reason code for a business unit |
| [**deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk) | Delete adherence adjustment reason codes in bulk for a business unit |
| [**deleteWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistory**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistory) | Delete staffing group allocations history created for a capacity plan before the given date |
| [**deleteWorkforcemanagementBusinessunitPlanninggroup**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitPlanninggroup) | Deletes the planning group |
| [**deleteWorkforcemanagementBusinessunitSchedulebid**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitSchedulebid) | Delete a schedule bid |
| [**deleteWorkforcemanagementBusinessunitSchedulebidGroup**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitSchedulebidGroup) | Delete a schedule bid group by bid group Id |
| [**deleteWorkforcemanagementBusinessunitSchedulingRun**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitSchedulingRun) | Cancel a scheduling run |
| [**deleteWorkforcemanagementBusinessunitServicegoaltemplate**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitServicegoaltemplate) | Delete a service goal template |
| [**deleteWorkforcemanagementBusinessunitStaffinggroup**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitStaffinggroup) | Deletes a staffing group |
| [**deleteWorkforcemanagementBusinessunitTimeofflimit**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitTimeofflimit) | Deletes a time-off limit object |
| [**deleteWorkforcemanagementBusinessunitTimeoffplan**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitTimeoffplan) | Deletes a time-off plan |
| [**deleteWorkforcemanagementBusinessunitWeekSchedule**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitWeekSchedule) | Delete a schedule |
| [**deleteWorkforcemanagementBusinessunitWeekShorttermforecast**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitWeekShorttermforecast) | Delete a short term forecast |
| [**deleteWorkforcemanagementBusinessunitWorkplanbid**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitWorkplanbid) | Delete a work plan bid |
| [**deleteWorkforcemanagementBusinessunitWorkplanbidGroup**](WorkforceManagementAPI#deleteWorkforcemanagementBusinessunitWorkplanbidGroup) | Delete a bid group by bid group Id |
| [**deleteWorkforcemanagementCalendarUrlIcs**](WorkforceManagementAPI#deleteWorkforcemanagementCalendarUrlIcs) | Disable generated calendar link for the current user |
| [**deleteWorkforcemanagementManagementunit**](WorkforceManagementAPI#deleteWorkforcemanagementManagementunit) | Delete management unit |
| [**deleteWorkforcemanagementManagementunitTimeofflimit**](WorkforceManagementAPI#deleteWorkforcemanagementManagementunitTimeofflimit) | Deletes a time off limit object. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId} instead |
| [**deleteWorkforcemanagementManagementunitTimeoffplan**](WorkforceManagementAPI#deleteWorkforcemanagementManagementunitTimeoffplan) | Deletes a time off plan. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans/{timeOffPlanId} instead |
| [**deleteWorkforcemanagementManagementunitWorkplan**](WorkforceManagementAPI#deleteWorkforcemanagementManagementunitWorkplan) | Delete a work plan |
| [**deleteWorkforcemanagementManagementunitWorkplanrotation**](WorkforceManagementAPI#deleteWorkforcemanagementManagementunitWorkplanrotation) | Delete a work plan rotation |
| [**getWorkforcemanagementAdherence**](WorkforceManagementAPI#getWorkforcemanagementAdherence) | Get a list of UserScheduleAdherence records for the requested users |
| [**getWorkforcemanagementAdherenceAdjustment**](WorkforceManagementAPI#getWorkforcemanagementAdherenceAdjustment) | Get an adherence adjustment for the current user |
| [**getWorkforcemanagementAdherenceExplanation**](WorkforceManagementAPI#getWorkforcemanagementAdherenceExplanation) | Get an adherence explanation for the current user |
| [**getWorkforcemanagementAdherenceExplanationsJob**](WorkforceManagementAPI#getWorkforcemanagementAdherenceExplanationsJob) | Query the status of an adherence explanation operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementAdherenceHistoricalBulkJob**](WorkforceManagementAPI#getWorkforcemanagementAdherenceHistoricalBulkJob) | Request to fetch the status of the historical adherence bulk job. Only the user who started the operation can query the status |
| [**getWorkforcemanagementAdherenceHistoricalJob**](WorkforceManagementAPI#getWorkforcemanagementAdherenceHistoricalJob) | Query the status of a historical adherence request operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementAgentAdherenceAdjustment**](WorkforceManagementAPI#getWorkforcemanagementAgentAdherenceAdjustment) | Get an adherence adjustment for the requested agent |
| [**getWorkforcemanagementAgentAdherenceExplanation**](WorkforceManagementAPI#getWorkforcemanagementAgentAdherenceExplanation) | Get an adherence explanation |
| [**getWorkforcemanagementAgentManagementunit**](WorkforceManagementAPI#getWorkforcemanagementAgentManagementunit) | Get the management unit to which the agent belongs |
| [**getWorkforcemanagementAgentsMeAdherenceHistoricalJob**](WorkforceManagementAPI#getWorkforcemanagementAgentsMeAdherenceHistoricalJob) | Request to fetch the status of the agent adherence job. Only the user who started the operation can query the status |
| [**getWorkforcemanagementAgentsMeManagementunit**](WorkforceManagementAPI#getWorkforcemanagementAgentsMeManagementunit) | Get the management unit to which the currently logged in agent belongs |
| [**getWorkforcemanagementAlternativeshiftsOffersJob**](WorkforceManagementAPI#getWorkforcemanagementAlternativeshiftsOffersJob) | Query the status of an alternative shift offers operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementAlternativeshiftsOffersSearchJob**](WorkforceManagementAPI#getWorkforcemanagementAlternativeshiftsOffersSearchJob) | Query the status of an alternative shift search offers operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementAlternativeshiftsSettings**](WorkforceManagementAPI#getWorkforcemanagementAlternativeshiftsSettings) | Get alternative shifts settings from the current logged in agent’s business unit |
| [**getWorkforcemanagementAlternativeshiftsTrade**](WorkforceManagementAPI#getWorkforcemanagementAlternativeshiftsTrade) | Get my alternative shift trade by trade ID |
| [**getWorkforcemanagementAlternativeshiftsTrades**](WorkforceManagementAPI#getWorkforcemanagementAlternativeshiftsTrades) | Get a list of my alternative shifts trades |
| [**getWorkforcemanagementAlternativeshiftsTradesJob**](WorkforceManagementAPI#getWorkforcemanagementAlternativeshiftsTradesJob) | Query the status of an alternative shift trades operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementAlternativeshiftsTradesStateJob**](WorkforceManagementAPI#getWorkforcemanagementAlternativeshiftsTradesStateJob) | Query the status of an alternative shift trade state operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementBusinessunit**](WorkforceManagementAPI#getWorkforcemanagementBusinessunit) | Get business unit |
| [**getWorkforcemanagementBusinessunitActivitycode**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivitycode) | Get an activity code |
| [**getWorkforcemanagementBusinessunitActivitycodes**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivitycodes) | Get activity codes |
| [**getWorkforcemanagementBusinessunitActivityplan**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplan) | Get an activity plan |
| [**getWorkforcemanagementBusinessunitActivityplanDeletionsJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplanDeletionsJob) | Gets an activity plan deletion job |
| [**getWorkforcemanagementBusinessunitActivityplanJobs**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplanJobs) | Gets the latest job for an activity plan in the business unit |
| [**getWorkforcemanagementBusinessunitActivityplanOccurrence**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplanOccurrence) | Get a specific occurrence for the activity plan |
| [**getWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJob) | Gets an occurrence deletion job |
| [**getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJob) | Gets a session users deletion job |
| [**getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJob) | Gets an activity plan sessions deletion job |
| [**getWorkforcemanagementBusinessunitActivityplanOccurrences**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplanOccurrences) | Get all occurrences for an activity plan |
| [**getWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJob) | Gets an occurrences deletion job |
| [**getWorkforcemanagementBusinessunitActivityplanRunsJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplanRunsJob) | Gets an activity plan run job |
| [**getWorkforcemanagementBusinessunitActivityplans**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplans) | Get activity plans |
| [**getWorkforcemanagementBusinessunitActivityplansJobs**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitActivityplansJobs) | Gets the latest job for all activity plans in the business unit |
| [**getWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk) | Get adherence adjustments in bulk by ID for a business unit |
| [**getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJob) | Query the status of an async adherence adjustments query job. Only the user who started the operation can query the status |
| [**getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs) | Get query job history for the logged in user. |
| [**getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode) | Get an adherence adjustment reason code for a business unit |
| [**getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes) | Get adherence adjustment reason codes for a business unit |
| [**getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk) | Get adherence adjustment reason codes in bulk by ID for a business unit. This API can return deleted reason codes. |
| [**getWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings) | Get adherence adjustments settings for a business unit |
| [**getWorkforcemanagementBusinessunitAlternativeshiftsSettings**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitAlternativeshiftsSettings) | Get alternative shifts settings for a business unit |
| [**getWorkforcemanagementBusinessunitAlternativeshiftsTrade**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitAlternativeshiftsTrade) | Get an alternative shifts trade in a business unit for a given trade ID |
| [**getWorkforcemanagementBusinessunitAlternativeshiftsTradesSearchJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitAlternativeshiftsTradesSearchJob) | Query the status of an alternative shift search trade operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementBusinessunitCapacityplan**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitCapacityplan) | Get a capacity plan |
| [**getWorkforcemanagementBusinessunitCapacityplanForecast**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitCapacityplanForecast) | Get a capacity plan&#39;s forecast inputs |
| [**getWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations) | Get a capacity plan&#39;s staffing group allocations |
| [**getWorkforcemanagementBusinessunitCapacityplanStaffingrequirements**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitCapacityplanStaffingrequirements) | Get a capacity plan&#39;s staffing requirements |
| [**getWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecast**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecast) | Get the latest long term staffing requirements for a business unit |
| [**getWorkforcemanagementBusinessunitCapacityplans**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitCapacityplans) | Get list of capacity plans for a business unit |
| [**getWorkforcemanagementBusinessunitDecisionmetricsJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitDecisionmetricsJob) | Gets the status of the given job |
| [**getWorkforcemanagementBusinessunitIntradayPlanninggroups**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitIntradayPlanninggroups) | Get intraday planning groups for the given date |
| [**getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJob) | Get status of the session export job |
| [**getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJob) | Get status of the historical export job |
| [**getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJob) | Get status of the snapshot export job |
| [**getWorkforcemanagementBusinessunitManagementunits**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitManagementunits) | Get all authorized management units in the business unit |
| [**getWorkforcemanagementBusinessunitMinimumstaffingSettings**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitMinimumstaffingSettings) | Get minimum staffing settings for a business unit |
| [**getWorkforcemanagementBusinessunitOpportunity**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitOpportunity) | Get opportunity details |
| [**getWorkforcemanagementBusinessunitPlanninggroup**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitPlanninggroup) | Get a planning group |
| [**getWorkforcemanagementBusinessunitPlanninggroups**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitPlanninggroups) | Gets list of planning groups |
| [**getWorkforcemanagementBusinessunitSchedulebid**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitSchedulebid) | Get a schedule bid |
| [**getWorkforcemanagementBusinessunitSchedulebidGroup**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitSchedulebidGroup) | Get a schedule bid group |
| [**getWorkforcemanagementBusinessunitSchedulebidGroupPreferences**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitSchedulebidGroupPreferences) | Get agents schedule bid preferences for a bid group |
| [**getWorkforcemanagementBusinessunitSchedulebidGroupsSummary**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitSchedulebidGroupsSummary) | Get summary of bid groups that belong to a schedule bid |
| [**getWorkforcemanagementBusinessunitSchedulebids**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitSchedulebids) | Get list of schedule bids |
| [**getWorkforcemanagementBusinessunitSchedulerSettings**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitSchedulerSettings) | Get scheduler settings for a business unit |
| [**getWorkforcemanagementBusinessunitSchedulingRun**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitSchedulingRun) | Get a scheduling run |
| [**getWorkforcemanagementBusinessunitSchedulingRunResult**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitSchedulingRunResult) | Get the result of a rescheduling operation |
| [**getWorkforcemanagementBusinessunitSchedulingRuns**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitSchedulingRuns) | Get the list of scheduling runs |
| [**getWorkforcemanagementBusinessunitServicegoaltemplate**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitServicegoaltemplate) | Get a service goal template |
| [**getWorkforcemanagementBusinessunitServicegoaltemplates**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitServicegoaltemplates) | Gets list of service goal templates |
| [**getWorkforcemanagementBusinessunitShifttradingTradesEvaluateJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitShifttradingTradesEvaluateJob) | View results of the evaluate shift trades in a management unit per week operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementBusinessunitShifttradingTradesQueryJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitShifttradingTradesQueryJob) | View results of the query shift trades in a management unit per user operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementBusinessunitShifttradingTradesStateBulkJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitShifttradingTradesStateBulkJob) | View results of bulk update trades states operation. Only the user who started the operation can query the status. |
| [**getWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJob) | View result of potential shift trade matches for the current user. Only the user who started the operation can query the status |
| [**getWorkforcemanagementBusinessunitShifttradingWeeksSummaryJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitShifttradingWeeksSummaryJob) | View results of the retrieve the summary of shift trades in a matched state per week operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementBusinessunitStaffinggroup**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitStaffinggroup) | Gets a staffing group |
| [**getWorkforcemanagementBusinessunitStaffinggroups**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitStaffinggroups) | Gets a list of staffing groups |
| [**getWorkforcemanagementBusinessunitTimeofflimit**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitTimeofflimit) | Gets a time-off limit object |
| [**getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJob**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJob) | Query the convert time-off limit granularity job operation. Only the user who started the operation can query the status. |
| [**getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJobs**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJobs) | Query the list of convert time-off limit granularity job operation. |
| [**getWorkforcemanagementBusinessunitTimeofflimits**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitTimeofflimits) | Gets a list of time-off limit objects |
| [**getWorkforcemanagementBusinessunitTimeoffplan**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitTimeoffplan) | Gets a time-off plan |
| [**getWorkforcemanagementBusinessunitTimeoffplans**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitTimeoffplans) | Gets a list of time-off plans |
| [**getWorkforcemanagementBusinessunitUsers**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitUsers) | Get users in the business unit |
| [**getWorkforcemanagementBusinessunitWeekSchedule**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekSchedule) | Get the metadata for the schedule, describing which management units and agents are in the scheduleSchedule data can then be loaded with the query route |
| [**getWorkforcemanagementBusinessunitWeekScheduleGenerationresults**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekScheduleGenerationresults) | Get the generation results for a generated schedule |
| [**getWorkforcemanagementBusinessunitWeekScheduleHeadcountforecast**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekScheduleHeadcountforecast) | Get the headcount forecast by planning group for the schedule |
| [**getWorkforcemanagementBusinessunitWeekScheduleHistoryAgent**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekScheduleHistoryAgent) | Loads agent&#39;s schedule history. |
| [**getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictions**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictions) | Get the performance prediction for the associated schedule |
| [**getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculation**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculation) | Get recalculated performance prediction result |
| [**getWorkforcemanagementBusinessunitWeekSchedules**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekSchedules) | Get the list of week schedules for the specified week |
| [**getWorkforcemanagementBusinessunitWeekShorttermforecast**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekShorttermforecast) | Get a short term forecast |
| [**getWorkforcemanagementBusinessunitWeekShorttermforecastData**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekShorttermforecastData) | Get the result of a short term forecast calculation |
| [**getWorkforcemanagementBusinessunitWeekShorttermforecastGenerationresults**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekShorttermforecastGenerationresults) | Gets the forecast generation results |
| [**getWorkforcemanagementBusinessunitWeekShorttermforecastLongtermforecastdata**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekShorttermforecastLongtermforecastdata) | Get the result of a long term forecast calculation |
| [**getWorkforcemanagementBusinessunitWeekShorttermforecastPlanninggroups**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekShorttermforecastPlanninggroups) | Gets the forecast planning group snapshot |
| [**getWorkforcemanagementBusinessunitWeekShorttermforecastStaffingrequirement**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekShorttermforecastStaffingrequirement) | Get the staffing requirement by planning group for a forecast |
| [**getWorkforcemanagementBusinessunitWeekShorttermforecasts**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWeekShorttermforecasts) | Get short term forecasts |
| [**getWorkforcemanagementBusinessunitWorkplanbid**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWorkplanbid) | Get a work plan bid |
| [**getWorkforcemanagementBusinessunitWorkplanbidGroup**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWorkplanbidGroup) | Get a bid group by bid group Id |
| [**getWorkforcemanagementBusinessunitWorkplanbidGroupPreferences**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWorkplanbidGroupPreferences) | Gets the work plan preferences of all the agents in the work plan bid group |
| [**getWorkforcemanagementBusinessunitWorkplanbidGroupsSummary**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWorkplanbidGroupsSummary) | Get summary of bid groups that belong to a work plan bid |
| [**getWorkforcemanagementBusinessunitWorkplanbids**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitWorkplanbids) | Get list of work plan bids |
| [**getWorkforcemanagementBusinessunits**](WorkforceManagementAPI#getWorkforcemanagementBusinessunits) | Get business units |
| [**getWorkforcemanagementBusinessunitsDivisionviews**](WorkforceManagementAPI#getWorkforcemanagementBusinessunitsDivisionviews) | Get business units across divisions |
| [**getWorkforcemanagementCalendarDataIcs**](WorkforceManagementAPI#getWorkforcemanagementCalendarDataIcs) | Get ics formatted calendar based on shareable link |
| [**getWorkforcemanagementCalendarUrlIcs**](WorkforceManagementAPI#getWorkforcemanagementCalendarUrlIcs) | Get existing calendar link for the current user |
| [**getWorkforcemanagementHistoricaldataBulkRemoveJob**](WorkforceManagementAPI#getWorkforcemanagementHistoricaldataBulkRemoveJob) | Retrieves delete job status for historical data imports associated with the job id |
| [**getWorkforcemanagementHistoricaldataBulkRemoveJobs**](WorkforceManagementAPI#getWorkforcemanagementHistoricaldataBulkRemoveJobs) | Retrieves all delete job status for historical data |
| [**getWorkforcemanagementHistoricaldataImportstatus**](WorkforceManagementAPI#getWorkforcemanagementHistoricaldataImportstatus) | Retrieves status of the historical data imports of the organization |
| [**getWorkforcemanagementHistoricaldataImportstatusJobId**](WorkforceManagementAPI#getWorkforcemanagementHistoricaldataImportstatusJobId) | Retrieves status of the historical data imports associated with job id |
| [**getWorkforcemanagementIntegrationsHris**](WorkforceManagementAPI#getWorkforcemanagementIntegrationsHris) | Get integrations |
| [**getWorkforcemanagementIntegrationsHrisTimeofftypesJob**](WorkforceManagementAPI#getWorkforcemanagementIntegrationsHrisTimeofftypesJob) | Query the results of time off types job |
| [**getWorkforcemanagementManagementunit**](WorkforceManagementAPI#getWorkforcemanagementManagementunit) | Get management unit |
| [**getWorkforcemanagementManagementunitActivitycodes**](WorkforceManagementAPI#getWorkforcemanagementManagementunitActivitycodes) | Deprecated: Instead use /api/v2/workforcemanagement/businessunits/{businessUnitId}/activitycodes. Get the list of activity codes |
| [**getWorkforcemanagementManagementunitAdherence**](WorkforceManagementAPI#getWorkforcemanagementManagementunitAdherence) | Get a list of user schedule adherence records for the requested management unit |
| [**getWorkforcemanagementManagementunitAgent**](WorkforceManagementAPI#getWorkforcemanagementManagementunitAgent) | Get data for agent in the management unit |
| [**getWorkforcemanagementManagementunitAgentShifttrades**](WorkforceManagementAPI#getWorkforcemanagementManagementunitAgentShifttrades) | Gets all the shift trades for a given agent |
| [**getWorkforcemanagementManagementunitDecisionmetrics**](WorkforceManagementAPI#getWorkforcemanagementManagementunitDecisionmetrics) | Gets the decision metrics of all user in given management unit |
| [**getWorkforcemanagementManagementunitSelfscheduleSettings**](WorkforceManagementAPI#getWorkforcemanagementManagementunitSelfscheduleSettings) | Get admin self-scheduling settings for a management unit |
| [**getWorkforcemanagementManagementunitShifttradesMatched**](WorkforceManagementAPI#getWorkforcemanagementManagementunitShifttradesMatched) | Gets a summary of all shift trades in the matched state |
| [**getWorkforcemanagementManagementunitShifttradesUsers**](WorkforceManagementAPI#getWorkforcemanagementManagementunitShifttradesUsers) | Gets list of users available for whom you can send direct shift trade requests |
| [**getWorkforcemanagementManagementunitTimeofflimit**](WorkforceManagementAPI#getWorkforcemanagementManagementunitTimeofflimit) | Gets a time off limit object |
| [**getWorkforcemanagementManagementunitTimeofflimits**](WorkforceManagementAPI#getWorkforcemanagementManagementunitTimeofflimits) | Gets a list of time off limit objects under management unit. |
| [**getWorkforcemanagementManagementunitTimeoffplan**](WorkforceManagementAPI#getWorkforcemanagementManagementunitTimeoffplan) | Gets a time off plan. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans/{timeOffPlanId} instead |
| [**getWorkforcemanagementManagementunitTimeoffplans**](WorkforceManagementAPI#getWorkforcemanagementManagementunitTimeoffplans) | Gets a list of time off plans. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans instead |
| [**getWorkforcemanagementManagementunitUserTimeoffrequest**](WorkforceManagementAPI#getWorkforcemanagementManagementunitUserTimeoffrequest) | Get a time off request |
| [**getWorkforcemanagementManagementunitUserTimeoffrequestTimeofflimits**](WorkforceManagementAPI#getWorkforcemanagementManagementunitUserTimeoffrequestTimeofflimits) | Retrieves time off limit, allocated and waitlisted values according to specific time off request |
| [**getWorkforcemanagementManagementunitUserTimeoffrequests**](WorkforceManagementAPI#getWorkforcemanagementManagementunitUserTimeoffrequests) | Get a list of time off requests for a given user |
| [**getWorkforcemanagementManagementunitUsers**](WorkforceManagementAPI#getWorkforcemanagementManagementunitUsers) | Get users in the management unit |
| [**getWorkforcemanagementManagementunitWeekSchedule**](WorkforceManagementAPI#getWorkforcemanagementManagementunitWeekSchedule) | Deprecated.  Use the equivalent business unit resource instead. Get a week schedule |
| [**getWorkforcemanagementManagementunitWeekSchedules**](WorkforceManagementAPI#getWorkforcemanagementManagementunitWeekSchedules) | Deprecated.  Use the equivalent business unit resource instead. Get the list of schedules in a week in management unit |
| [**getWorkforcemanagementManagementunitWeekShifttrades**](WorkforceManagementAPI#getWorkforcemanagementManagementunitWeekShifttrades) | Gets all the shift trades for a given week |
| [**getWorkforcemanagementManagementunitWorkplan**](WorkforceManagementAPI#getWorkforcemanagementManagementunitWorkplan) | Get a work plan |
| [**getWorkforcemanagementManagementunitWorkplanrotation**](WorkforceManagementAPI#getWorkforcemanagementManagementunitWorkplanrotation) | Get a work plan rotation |
| [**getWorkforcemanagementManagementunitWorkplanrotations**](WorkforceManagementAPI#getWorkforcemanagementManagementunitWorkplanrotations) | Get work plan rotations |
| [**getWorkforcemanagementManagementunitWorkplans**](WorkforceManagementAPI#getWorkforcemanagementManagementunitWorkplans) | Get work plans |
| [**getWorkforcemanagementManagementunits**](WorkforceManagementAPI#getWorkforcemanagementManagementunits) | Get management units |
| [**getWorkforcemanagementManagementunitsDivisionviews**](WorkforceManagementAPI#getWorkforcemanagementManagementunitsDivisionviews) | Get management units across divisions |
| [**getWorkforcemanagementNotifications**](WorkforceManagementAPI#getWorkforcemanagementNotifications) | Get a list of notifications for the current user |
| [**getWorkforcemanagementSchedulebidPreference**](WorkforceManagementAPI#getWorkforcemanagementSchedulebidPreference) | Gets an agent&#39;s schedule bidding preference |
| [**getWorkforcemanagementSchedulebidSchedulesets**](WorkforceManagementAPI#getWorkforcemanagementSchedulebidSchedulesets) | Gets an agent&#39;s schedule sets for a bid |
| [**getWorkforcemanagementSchedulebids**](WorkforceManagementAPI#getWorkforcemanagementSchedulebids) | Gets the list of schedule bids that belong to an agent. It will fetch an open bid or upcoming bid or a bid that is closed recently |
| [**getWorkforcemanagementSchedulingjob**](WorkforceManagementAPI#getWorkforcemanagementSchedulingjob) | Get status of the scheduling job |
| [**getWorkforcemanagementSelfscheduleActivitymove**](WorkforceManagementAPI#getWorkforcemanagementSelfscheduleActivitymove) | Lookup a single agent activity move based on its identifier |
| [**getWorkforcemanagementSelfscheduleJob**](WorkforceManagementAPI#getWorkforcemanagementSelfscheduleJob) | View result of create self-schedule activity move operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementSelfscheduleOffersJob**](WorkforceManagementAPI#getWorkforcemanagementSelfscheduleOffersJob) | View result of self-schedule search for best time for offer operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementSelfscheduleQuery**](WorkforceManagementAPI#getWorkforcemanagementSelfscheduleQuery) | Query self-schedule activity moves for agent |
| [**getWorkforcemanagementSelfscheduleSettings**](WorkforceManagementAPI#getWorkforcemanagementSelfscheduleSettings) | Agent gets the self-schedule management unit settings. |
| [**getWorkforcemanagementShifttrades**](WorkforceManagementAPI#getWorkforcemanagementShifttrades) | Gets all of my shift trades |
| [**getWorkforcemanagementShifttradingTradeJob**](WorkforceManagementAPI#getWorkforcemanagementShifttradingTradeJob) | View result of update trade operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementShifttradingTradeMatchJob**](WorkforceManagementAPI#getWorkforcemanagementShifttradingTradeMatchJob) | View result of match shift trade operation. Only the receiving user who started the operation can query the status. |
| [**getWorkforcemanagementShifttradingTradeStateJob**](WorkforceManagementAPI#getWorkforcemanagementShifttradingTradeStateJob) | View result of update trade state operation. Only the user who started the operation can query the status. |
| [**getWorkforcemanagementShifttradingTradesJob**](WorkforceManagementAPI#getWorkforcemanagementShifttradingTradesJob) | View result of create trade operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementShifttradingTradesMineQueryJob**](WorkforceManagementAPI#getWorkforcemanagementShifttradingTradesMineQueryJob) | View results of retrieve all my shift trade operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementShrinkageJob**](WorkforceManagementAPI#getWorkforcemanagementShrinkageJob) | Request to fetch the status of the historical shrinkage query |
| [**getWorkforcemanagementTeamAdherence**](WorkforceManagementAPI#getWorkforcemanagementTeamAdherence) | Get a list of user schedule adherence records for the requested team |
| [**getWorkforcemanagementTimeoffbalanceJob**](WorkforceManagementAPI#getWorkforcemanagementTimeoffbalanceJob) | Query the results of time off types job |
| [**getWorkforcemanagementTimeoffrequest**](WorkforceManagementAPI#getWorkforcemanagementTimeoffrequest) | Get a time off request for the current user |
| [**getWorkforcemanagementTimeoffrequestWaitlistpositions**](WorkforceManagementAPI#getWorkforcemanagementTimeoffrequestWaitlistpositions) | Get the daily waitlist positions of a time off request for the current user |
| [**getWorkforcemanagementTimeoffrequests**](WorkforceManagementAPI#getWorkforcemanagementTimeoffrequests) | Get a list of time off requests for the current user |
| [**getWorkforcemanagementTimeoffrequestsEvaluateJob**](WorkforceManagementAPI#getWorkforcemanagementTimeoffrequestsEvaluateJob) | Query the status of time-off request evaluation job operation. Only the user who started the operation can query the status |
| [**getWorkforcemanagementUnavailabletimesSettings**](WorkforceManagementAPI#getWorkforcemanagementUnavailabletimesSettings) | Get availability management unit&#39;s settings for agent |
| [**getWorkforcemanagementUnavailabletimesValidationJob**](WorkforceManagementAPI#getWorkforcemanagementUnavailabletimesValidationJob) | Query agent unavailable times validation job |
| [**getWorkforcemanagementUserWorkplanbidranks**](WorkforceManagementAPI#getWorkforcemanagementUserWorkplanbidranks) | Get work plan bid ranks for a user |
| [**getWorkforcemanagementWorkplanbidPreferences**](WorkforceManagementAPI#getWorkforcemanagementWorkplanbidPreferences) | Gets an agent&#39;s work plan bidding preference |
| [**getWorkforcemanagementWorkplanbidWorkplans**](WorkforceManagementAPI#getWorkforcemanagementWorkplanbidWorkplans) | Gets an agent&#39;s work plans for a bid |
| [**getWorkforcemanagementWorkplanbids**](WorkforceManagementAPI#getWorkforcemanagementWorkplanbids) | Gets the list of work plan bids that belong to an agent |
| [**patchWorkforcemanagementAdherenceAdjustment**](WorkforceManagementAPI#patchWorkforcemanagementAdherenceAdjustment) | Update an adherence adjustment for the current user |
| [**patchWorkforcemanagementAgentAdherenceAdjustment**](WorkforceManagementAPI#patchWorkforcemanagementAgentAdherenceAdjustment) | Update an adherence adjustment for the requested agent |
| [**patchWorkforcemanagementAgentAdherenceExplanation**](WorkforceManagementAPI#patchWorkforcemanagementAgentAdherenceExplanation) | Update an adherence explanation |
| [**patchWorkforcemanagementAgentUnavailabletimes**](WorkforceManagementAPI#patchWorkforcemanagementAgentUnavailabletimes) | Update unavailable times for the requested agent |
| [**patchWorkforcemanagementAlternativeshiftsTrade**](WorkforceManagementAPI#patchWorkforcemanagementAlternativeshiftsTrade) | Update my alternative shifts trade by trade ID |
| [**patchWorkforcemanagementAlternativeshiftsTradesStateJobs**](WorkforceManagementAPI#patchWorkforcemanagementAlternativeshiftsTradesStateJobs) | Bulk update alternative shift trade states |
| [**patchWorkforcemanagementBusinessunit**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunit) | Update business unit |
| [**patchWorkforcemanagementBusinessunitActivitycode**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitActivitycode) | Update an activity code |
| [**patchWorkforcemanagementBusinessunitActivitycodesBulk**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitActivitycodesBulk) | Update multiple activity codes |
| [**patchWorkforcemanagementBusinessunitActivityplan**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitActivityplan) | Update an activity plan |
| [**patchWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk) | Update adherence adjustments in bulk for a business unit |
| [**patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode) | Update an adherence adjustment reason code for a business unit |
| [**patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk) | Update adherence adjustment reason codes in bulk for a business unit |
| [**patchWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings) | Update adherence adjustments settings for a business unit |
| [**patchWorkforcemanagementBusinessunitAlternativeshiftsSettings**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitAlternativeshiftsSettings) | Update alternative shifts settings for a business unit |
| [**patchWorkforcemanagementBusinessunitCapacityplan**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitCapacityplan) | Update a capacity plan configuration |
| [**patchWorkforcemanagementBusinessunitMinimumstaffingSettings**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitMinimumstaffingSettings) | Update minimum staffing settings for a business unit |
| [**patchWorkforcemanagementBusinessunitOpportunity**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitOpportunity) | Update the opportunity |
| [**patchWorkforcemanagementBusinessunitPlanninggroup**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitPlanninggroup) | Updates the planning group |
| [**patchWorkforcemanagementBusinessunitSchedulebid**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitSchedulebid) | Update a schedule bid |
| [**patchWorkforcemanagementBusinessunitSchedulebidGroup**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitSchedulebidGroup) | Update a schedule bid group by bid group Id |
| [**patchWorkforcemanagementBusinessunitSchedulebidGroupPreferences**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitSchedulebidGroupPreferences) | Overrides the assigned schedule bid for the specified agents |
| [**patchWorkforcemanagementBusinessunitSchedulerSettings**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitSchedulerSettings) | Update scheduler settings for a business unit |
| [**patchWorkforcemanagementBusinessunitSchedulingRun**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitSchedulingRun) | Mark a schedule run as applied |
| [**patchWorkforcemanagementBusinessunitServicegoaltemplate**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitServicegoaltemplate) | Updates a service goal template |
| [**patchWorkforcemanagementBusinessunitStaffinggroup**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitStaffinggroup) | Updates a staffing group |
| [**patchWorkforcemanagementBusinessunitTimeoffplan**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitTimeoffplan) | Updates a time-off plan |
| [**patchWorkforcemanagementBusinessunitWorkplanbid**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitWorkplanbid) | Update work plan bid |
| [**patchWorkforcemanagementBusinessunitWorkplanbidGroup**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitWorkplanbidGroup) | Update a bid group by bid group Id |
| [**patchWorkforcemanagementBusinessunitWorkplanbidGroupPreferences**](WorkforceManagementAPI#patchWorkforcemanagementBusinessunitWorkplanbidGroupPreferences) | Overrides the assigned work plan for the specified agents |
| [**patchWorkforcemanagementManagementunit**](WorkforceManagementAPI#patchWorkforcemanagementManagementunit) | Update the requested management unit |
| [**patchWorkforcemanagementManagementunitAgents**](WorkforceManagementAPI#patchWorkforcemanagementManagementunitAgents) | Update agent configurations |
| [**patchWorkforcemanagementManagementunitAgentsWorkplansBulk**](WorkforceManagementAPI#patchWorkforcemanagementManagementunitAgentsWorkplansBulk) | Updates agent work plan configuration |
| [**patchWorkforcemanagementManagementunitSelfscheduleSettings**](WorkforceManagementAPI#patchWorkforcemanagementManagementunitSelfscheduleSettings) | Update admin self-scheduling settings for a management unit |
| [**patchWorkforcemanagementManagementunitTimeofflimit**](WorkforceManagementAPI#patchWorkforcemanagementManagementunitTimeofflimit) | Updates a time off limit object. |
| [**patchWorkforcemanagementManagementunitTimeoffplan**](WorkforceManagementAPI#patchWorkforcemanagementManagementunitTimeoffplan) | Updates a time off plan. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans/{timeOffPlanId} instead |
| [**patchWorkforcemanagementManagementunitTimeoffrequestUserIntegrationstatus**](WorkforceManagementAPI#patchWorkforcemanagementManagementunitTimeoffrequestUserIntegrationstatus) | Set integration status for a time off request. |
| [**patchWorkforcemanagementManagementunitUnavailabletimesSettings**](WorkforceManagementAPI#patchWorkforcemanagementManagementunitUnavailabletimesSettings) | Update management unit availability settings |
| [**patchWorkforcemanagementManagementunitUserTimeoffrequest**](WorkforceManagementAPI#patchWorkforcemanagementManagementunitUserTimeoffrequest) | Update a time off request |
| [**patchWorkforcemanagementManagementunitWeekShifttrade**](WorkforceManagementAPI#patchWorkforcemanagementManagementunitWeekShifttrade) | Updates a shift trade. This route can only be called by the initiating agent |
| [**patchWorkforcemanagementManagementunitWorkplan**](WorkforceManagementAPI#patchWorkforcemanagementManagementunitWorkplan) | Update a work plan |
| [**patchWorkforcemanagementManagementunitWorkplanrotation**](WorkforceManagementAPI#patchWorkforcemanagementManagementunitWorkplanrotation) | Update a work plan rotation |
| [**patchWorkforcemanagementTimeoffrequest**](WorkforceManagementAPI#patchWorkforcemanagementTimeoffrequest) | Update a time off request for the current user |
| [**patchWorkforcemanagementTimeoffrequestsEvaluateJobStatus**](WorkforceManagementAPI#patchWorkforcemanagementTimeoffrequestsEvaluateJobStatus) | Update status of time-off request evaluation job operation |
| [**patchWorkforcemanagementUnavailabletimes**](WorkforceManagementAPI#patchWorkforcemanagementUnavailabletimes) | Update agent unavailable times |
| [**patchWorkforcemanagementUserWorkplanbidranks**](WorkforceManagementAPI#patchWorkforcemanagementUserWorkplanbidranks) | Update work plan bid ranks for a user |
| [**patchWorkforcemanagementUsersWorkplanbidranksBulk**](WorkforceManagementAPI#patchWorkforcemanagementUsersWorkplanbidranksBulk) | Update bulk work plan bid ranks on users. Max 50 users can be updated at a time. |
| [**patchWorkforcemanagementWorkplanbidPreferences**](WorkforceManagementAPI#patchWorkforcemanagementWorkplanbidPreferences) | Update an agent&#39;s work plan bidding preference |
| [**postWorkforcemanagementAdherenceAdjustments**](WorkforceManagementAPI#postWorkforcemanagementAdherenceAdjustments) | Submit an adherence adjustment for the current user |
| [**postWorkforcemanagementAdherenceAdjustmentsQuery**](WorkforceManagementAPI#postWorkforcemanagementAdherenceAdjustmentsQuery) | Query adherence adjustments for the current user |
| [**postWorkforcemanagementAdherenceExplanations**](WorkforceManagementAPI#postWorkforcemanagementAdherenceExplanations) | Submit an adherence explanation for the current user |
| [**postWorkforcemanagementAdherenceExplanationsQuery**](WorkforceManagementAPI#postWorkforcemanagementAdherenceExplanationsQuery) | Query adherence explanations for the current user |
| [**postWorkforcemanagementAdherenceHistoricalBulk**](WorkforceManagementAPI#postWorkforcemanagementAdherenceHistoricalBulk) | Request a historical adherence report in bulk |
| [**postWorkforcemanagementAgentAdherenceAdjustments**](WorkforceManagementAPI#postWorkforcemanagementAgentAdherenceAdjustments) | Submit an adherence adjustment on behalf of the requested agent |
| [**postWorkforcemanagementAgentAdherenceAdjustmentsQuery**](WorkforceManagementAPI#postWorkforcemanagementAgentAdherenceAdjustmentsQuery) | Query adherence adjustments for the requested agent |
| [**postWorkforcemanagementAgentAdherenceExplanations**](WorkforceManagementAPI#postWorkforcemanagementAgentAdherenceExplanations) | Add an adherence explanation for the requested user |
| [**postWorkforcemanagementAgentAdherenceExplanationsQuery**](WorkforceManagementAPI#postWorkforcemanagementAgentAdherenceExplanationsQuery) | Query adherence explanations for the given agent across a specified range |
| [**postWorkforcemanagementAgentUnavailabletimesQuery**](WorkforceManagementAPI#postWorkforcemanagementAgentUnavailabletimesQuery) | Get agent unavailable times |
| [**postWorkforcemanagementAgents**](WorkforceManagementAPI#postWorkforcemanagementAgents) | Move agents in and out of management unit |
| [**postWorkforcemanagementAgentsIntegrationsHrisQuery**](WorkforceManagementAPI#postWorkforcemanagementAgentsIntegrationsHrisQuery) | Query integrations for agents |
| [**postWorkforcemanagementAgentsMeAdherenceHistoricalJobs**](WorkforceManagementAPI#postWorkforcemanagementAgentsMeAdherenceHistoricalJobs) | Request an agent historical adherence report |
| [**postWorkforcemanagementAgentsMePossibleworkshifts**](WorkforceManagementAPI#postWorkforcemanagementAgentsMePossibleworkshifts) | Get agent possible work shifts for requested time frame |
| [**postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkAdd**](WorkforceManagementAPI#postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkAdd) | Bulk add enrollments to opportunities for the authenticated agent |
| [**postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkStatusesUpdate**](WorkforceManagementAPI#postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkStatusesUpdate) | Bulk update enrollment status for the authenticated agent |
| [**postWorkforcemanagementAgentsOpportunitiesQuery**](WorkforceManagementAPI#postWorkforcemanagementAgentsOpportunitiesQuery) | Query opportunities for the authenticated agent |
| [**postWorkforcemanagementAgentschedulesManagementunitsMine**](WorkforceManagementAPI#postWorkforcemanagementAgentschedulesManagementunitsMine) | Fetch agent schedules for the logged in user&#39;s management unit |
| [**postWorkforcemanagementAgentschedulesMine**](WorkforceManagementAPI#postWorkforcemanagementAgentschedulesMine) | Get published schedule for the current user |
| [**postWorkforcemanagementAlternativeshiftsOffersJobs**](WorkforceManagementAPI#postWorkforcemanagementAlternativeshiftsOffersJobs) | Request a list of alternative shift offers for a given schedule |
| [**postWorkforcemanagementAlternativeshiftsOffersSearchJobs**](WorkforceManagementAPI#postWorkforcemanagementAlternativeshiftsOffersSearchJobs) | Request a search of alternative shift offers for a given shift |
| [**postWorkforcemanagementAlternativeshiftsTrades**](WorkforceManagementAPI#postWorkforcemanagementAlternativeshiftsTrades) | Create my alternative shift trade using an existing offer&#39;s jobId |
| [**postWorkforcemanagementBusinessunitActivitycodes**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitActivitycodes) | Create a new activity code |
| [**postWorkforcemanagementBusinessunitActivityplanDeletionsJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitActivityplanDeletionsJobs) | Delete an activity plan |
| [**postWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJobs) | Delete an occurrence for the activity plan |
| [**postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJobs) | Triggers a job to delete users from a session in the activity plan occurrence |
| [**postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJobs) | Triggers a job to delete sessions for the activity plan occurrence |
| [**postWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJobs) | Delete occurrences for the activity plan |
| [**postWorkforcemanagementBusinessunitActivityplanRunsJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitActivityplanRunsJobs) | Run an activity plan manually |
| [**postWorkforcemanagementBusinessunitActivityplans**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitActivityplans) | Create an activity plan |
| [**postWorkforcemanagementBusinessunitAdherenceAdjustmentsQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitAdherenceAdjustmentsQuery) | Query adherence adjustments for a business unit. Results will be returned using cursor pagination |
| [**postWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs) | Creates an async query job for adherence adjustments in a business unit. |
| [**postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes) | Create an adherence adjustment reason code for a business unit |
| [**postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk) | Create adherence adjustment reason codes in bulk for a business unit |
| [**postWorkforcemanagementBusinessunitAdherenceExplanationsQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitAdherenceExplanationsQuery) | Query adherence explanations across an entire business unit for the requested period |
| [**postWorkforcemanagementBusinessunitAgentschedulesSearch**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitAgentschedulesSearch) | Search published schedules |
| [**postWorkforcemanagementBusinessunitAlternativeshiftsTradesSearch**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitAlternativeshiftsTradesSearch) | List alternative shifts trades for a given management unit or agent |
| [**postWorkforcemanagementBusinessunitCapacityplanCopy**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitCapacityplanCopy) | Copy a capacity plan |
| [**postWorkforcemanagementBusinessunitCapacityplanRequirementGenerate**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitCapacityplanRequirementGenerate) | Regenerate requirements for capacity plan |
| [**postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations) | Create staffing group allocations for a capacity plan |
| [**postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistoryQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistoryQuery) | Query staffing groups allocations history for a capacity plan |
| [**postWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecastForceregenerate**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecastForceregenerate) | Force regenerate the latest long term staffing requirements for a business unit |
| [**postWorkforcemanagementBusinessunitCapacityplans**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitCapacityplans) | Create a new capacity plan |
| [**postWorkforcemanagementBusinessunitCapacityplansBulkRemove**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitCapacityplansBulkRemove) | Delete capacity plans in a business unit |
| [**postWorkforcemanagementBusinessunitCapacityplansForecastUploadurls**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitCapacityplansForecastUploadurls) | Creates signed upload URLs for importing hourly and daily forecasts for a capacity plan |
| [**postWorkforcemanagementBusinessunitDecisionmetricsUpdate**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitDecisionmetricsUpdate) | Initiates the decision metrics update process |
| [**postWorkforcemanagementBusinessunitDecisionmetricsUpdateUploadurl**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitDecisionmetricsUpdateUploadurl) | Creates a signed upload URL for updating decision metrics |
| [**postWorkforcemanagementBusinessunitIntraday**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitIntraday) | Get intraday data for the given date for the requested planningGroupIds |
| [**postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJobs) | Create a session export job |
| [**postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJobs) | Create a historical export job |
| [**postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJobs) | Create a snapshot export job |
| [**postWorkforcemanagementBusinessunitOpportunitiesBulkAdd**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitOpportunitiesBulkAdd) | Bulk add opportunities |
| [**postWorkforcemanagementBusinessunitOpportunitiesBulkPublish**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitOpportunitiesBulkPublish) | Bulk publish opportunities |
| [**postWorkforcemanagementBusinessunitOpportunitiesBulkRemove**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitOpportunitiesBulkRemove) | Bulk remove opportunities |
| [**postWorkforcemanagementBusinessunitOpportunitiesBulkStatusesUpdate**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitOpportunitiesBulkStatusesUpdate) | Bulk update opportunities status |
| [**postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsBulkStatusesUpdate**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsBulkStatusesUpdate) | Bulk update enrollment status |
| [**postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsQuery) | Query enrollments |
| [**postWorkforcemanagementBusinessunitOpportunitiesExternalactivitiesQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitOpportunitiesExternalactivitiesQuery) | Query opportunities by external activity IDs |
| [**postWorkforcemanagementBusinessunitOpportunitiesQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitOpportunitiesQuery) | Query opportunities within the specified date range |
| [**postWorkforcemanagementBusinessunitPlanninggroups**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitPlanninggroups) | Adds a new planning group |
| [**postWorkforcemanagementBusinessunitSchedulebidCopy**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitSchedulebidCopy) | Copy a schedule bid |
| [**postWorkforcemanagementBusinessunitSchedulebidGroups**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitSchedulebidGroups) | Add a bid group in a given schedule bid |
| [**postWorkforcemanagementBusinessunitSchedulebids**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitSchedulebids) | Create a new schedule bid |
| [**postWorkforcemanagementBusinessunitSchedulebidsEffectiveschedulesets**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitSchedulebidsEffectiveschedulesets) | Fetch all the agents with effective schedule set for the given BU |
| [**postWorkforcemanagementBusinessunitServicegoaltemplates**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitServicegoaltemplates) | Adds a new service goal template |
| [**postWorkforcemanagementBusinessunitShifttradingTradesEvaluateJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitShifttradingTradesEvaluateJobs) | Queries and evaluates against shift trade configuration shift trades in a management unit per week |
| [**postWorkforcemanagementBusinessunitShifttradingTradesQueryJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitShifttradingTradesQueryJobs) | Queries shift trades in a management unit per user |
| [**postWorkforcemanagementBusinessunitShifttradingTradesStateBulkJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitShifttradingTradesStateBulkJobs) | Bulk update multiple trade states. Permits a supervisor to approve or deny multiple trades. |
| [**postWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJobs) | Start an async job to find potential shift trade matches for the current receiving user |
| [**postWorkforcemanagementBusinessunitShifttradingWeeksSummaryJobs**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitShifttradingWeeksSummaryJobs) | Retrieves the summary of shift trades in a matched state per week |
| [**postWorkforcemanagementBusinessunitStaffinggroups**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitStaffinggroups) | Creates a new staffing group |
| [**postWorkforcemanagementBusinessunitStaffinggroupsPlanninggroupsQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitStaffinggroupsPlanninggroupsQuery) | Gets a list of planning group to staffing groups list association |
| [**postWorkforcemanagementBusinessunitStaffinggroupsQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitStaffinggroupsQuery) | Gets staffing group associations for a list of user IDs |
| [**postWorkforcemanagementBusinessunitTimeofflimitGranularityconversion**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitTimeofflimitGranularityconversion) | Converts existing time-off limit to another granularity. |
| [**postWorkforcemanagementBusinessunitTimeofflimitValuesImport**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitTimeofflimitValuesImport) | Starts importing the uploaded time-off limit values |
| [**postWorkforcemanagementBusinessunitTimeofflimitValuesImportUploadurl**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitTimeofflimitValuesImportUploadurl) | Creates a signed upload URL for importing values into time-off limit |
| [**postWorkforcemanagementBusinessunitTimeofflimitValuesQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitTimeofflimitValuesQuery) | Retrieves time-off limit related values based on a given set of filters. |
| [**postWorkforcemanagementBusinessunitTimeofflimits**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitTimeofflimits) | Creates a new time-off limit object |
| [**postWorkforcemanagementBusinessunitTimeofflimitsValuesQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitTimeofflimitsValuesQuery) | Retrieves time-off limit related values based on a given set of filters. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/values/query instead |
| [**postWorkforcemanagementBusinessunitTimeoffplans**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitTimeoffplans) | Creates a new time-off plan |
| [**postWorkforcemanagementBusinessunitUnavailabletimesSchedulesQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitUnavailabletimesSchedulesQuery) | Get agent schedule generation unavailable times |
| [**postWorkforcemanagementBusinessunitUnavailabletimesSettingsQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitUnavailabletimesSettingsQuery) | Query availability management units settings |
| [**postWorkforcemanagementBusinessunitWeekScheduleAgentschedulesQuery**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekScheduleAgentschedulesQuery) | Loads agent schedule data from the schedule. Used in combination with the metadata route |
| [**postWorkforcemanagementBusinessunitWeekScheduleCopy**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekScheduleCopy) | Copy a schedule |
| [**postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculations**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculations) | Request a daily recalculation of the performance prediction for the associated schedule |
| [**postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculationsUploadurl**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculationsUploadurl) | Upload daily activity changes to be able to request a performance prediction recalculation |
| [**postWorkforcemanagementBusinessunitWeekScheduleReschedule**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekScheduleReschedule) | Start a rescheduling run |
| [**postWorkforcemanagementBusinessunitWeekScheduleUpdate**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekScheduleUpdate) | Starts processing a schedule update |
| [**postWorkforcemanagementBusinessunitWeekScheduleUpdateUploadurl**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekScheduleUpdateUploadurl) | Creates a signed upload URL for updating a schedule |
| [**postWorkforcemanagementBusinessunitWeekSchedules**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekSchedules) | Create a blank schedule |
| [**postWorkforcemanagementBusinessunitWeekSchedulesGenerate**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekSchedulesGenerate) | Generate a schedule |
| [**postWorkforcemanagementBusinessunitWeekSchedulesImport**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekSchedulesImport) | Starts processing a schedule import |
| [**postWorkforcemanagementBusinessunitWeekSchedulesImportUploadurl**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekSchedulesImportUploadurl) | Creates a signed upload URL for importing a schedule |
| [**postWorkforcemanagementBusinessunitWeekShorttermforecastCopy**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekShorttermforecastCopy) | Copy a short term forecast |
| [**postWorkforcemanagementBusinessunitWeekShorttermforecastsGenerate**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekShorttermforecastsGenerate) | Generate a short term forecast |
| [**postWorkforcemanagementBusinessunitWeekShorttermforecastsImport**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekShorttermforecastsImport) | Starts importing the uploaded short term forecast |
| [**postWorkforcemanagementBusinessunitWeekShorttermforecastsImportUploadurl**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWeekShorttermforecastsImportUploadurl) | Creates a signed upload URL for importing a short term forecast |
| [**postWorkforcemanagementBusinessunitWorkplanbidCopy**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWorkplanbidCopy) | Copy a work plan bid |
| [**postWorkforcemanagementBusinessunitWorkplanbidGroups**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWorkplanbidGroups) | Add a bid group in a given work plan bid |
| [**postWorkforcemanagementBusinessunitWorkplanbids**](WorkforceManagementAPI#postWorkforcemanagementBusinessunitWorkplanbids) | Create a new work plan bid |
| [**postWorkforcemanagementBusinessunits**](WorkforceManagementAPI#postWorkforcemanagementBusinessunits) | Add a new business unit |
| [**postWorkforcemanagementCalendarUrlIcs**](WorkforceManagementAPI#postWorkforcemanagementCalendarUrlIcs) | Create a newly generated calendar link for the current user; if the current user has previously generated one, the generated link will be returned |
| [**postWorkforcemanagementHistoricaldataBulkRemoveJobs**](WorkforceManagementAPI#postWorkforcemanagementHistoricaldataBulkRemoveJobs) | Delete the list of the historical data import entries |
| [**postWorkforcemanagementHistoricaldataValidate**](WorkforceManagementAPI#postWorkforcemanagementHistoricaldataValidate) | Trigger validation process for historical import |
| [**postWorkforcemanagementIntegrationsHriTimeofftypesJobs**](WorkforceManagementAPI#postWorkforcemanagementIntegrationsHriTimeofftypesJobs) | Get list of time off types configured in integration |
| [**postWorkforcemanagementManagementunitAgentsWorkplansQuery**](WorkforceManagementAPI#postWorkforcemanagementManagementunitAgentsWorkplansQuery) | Get agents work plans configuration |
| [**postWorkforcemanagementManagementunitAgentschedulesSearch**](WorkforceManagementAPI#postWorkforcemanagementManagementunitAgentschedulesSearch) | Query published schedules for given given time range for set of users |
| [**postWorkforcemanagementManagementunitHistoricaladherencequery**](WorkforceManagementAPI#postWorkforcemanagementManagementunitHistoricaladherencequery) | Request a historical adherence report |
| [**postWorkforcemanagementManagementunitMove**](WorkforceManagementAPI#postWorkforcemanagementManagementunitMove) | Move the requested management unit to a new business unit |
| [**postWorkforcemanagementManagementunitSchedulesSearch**](WorkforceManagementAPI#postWorkforcemanagementManagementunitSchedulesSearch) | Query published schedules for given given time range for set of users |
| [**postWorkforcemanagementManagementunitShrinkageJobs**](WorkforceManagementAPI#postWorkforcemanagementManagementunitShrinkageJobs) | Request a historical shrinkage report |
| [**postWorkforcemanagementManagementunitTimeofflimits**](WorkforceManagementAPI#postWorkforcemanagementManagementunitTimeofflimits) | Creates a new time off limit object under management unit. |
| [**postWorkforcemanagementManagementunitTimeofflimitsValuesQuery**](WorkforceManagementAPI#postWorkforcemanagementManagementunitTimeofflimitsValuesQuery) | Retrieves time off limit related values based on a given set of filters. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/values/query instead |
| [**postWorkforcemanagementManagementunitTimeoffplans**](WorkforceManagementAPI#postWorkforcemanagementManagementunitTimeoffplans) | Creates a new time off plan. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans instead |
| [**postWorkforcemanagementManagementunitTimeoffrequests**](WorkforceManagementAPI#postWorkforcemanagementManagementunitTimeoffrequests) | Create a new time off request |
| [**postWorkforcemanagementManagementunitTimeoffrequestsEvaluateJobs**](WorkforceManagementAPI#postWorkforcemanagementManagementunitTimeoffrequestsEvaluateJobs) | Evaluate a list of time-off requests for auto-approval |
| [**postWorkforcemanagementManagementunitTimeoffrequestsIntegrationstatusQuery**](WorkforceManagementAPI#postWorkforcemanagementManagementunitTimeoffrequestsIntegrationstatusQuery) | Retrieves integration statuses for a list of time off requests |
| [**postWorkforcemanagementManagementunitTimeoffrequestsQuery**](WorkforceManagementAPI#postWorkforcemanagementManagementunitTimeoffrequestsQuery) | Fetches time off requests matching the conditions specified in the request body |
| [**postWorkforcemanagementManagementunitTimeoffrequestsWaitlistpositionsQuery**](WorkforceManagementAPI#postWorkforcemanagementManagementunitTimeoffrequestsWaitlistpositionsQuery) | Retrieves daily waitlist position for a list of time off requests |
| [**postWorkforcemanagementManagementunitUserTimeoffbalanceJobs**](WorkforceManagementAPI#postWorkforcemanagementManagementunitUserTimeoffbalanceJobs) | Query time off balances for a given user for specified activity code and dates |
| [**postWorkforcemanagementManagementunitUserTimeoffrequestTimeoffbalanceJobs**](WorkforceManagementAPI#postWorkforcemanagementManagementunitUserTimeoffrequestTimeoffbalanceJobs) | Query time off balances for dates spanned by a given time off request |
| [**postWorkforcemanagementManagementunitUserTimeoffrequestsEstimate**](WorkforceManagementAPI#postWorkforcemanagementManagementunitUserTimeoffrequestsEstimate) | Estimates available time off for an agent |
| [**postWorkforcemanagementManagementunitWeekShifttradeMatch**](WorkforceManagementAPI#postWorkforcemanagementManagementunitWeekShifttradeMatch) | Matches a shift trade. This route can only be called by the receiving agent |
| [**postWorkforcemanagementManagementunitWeekShifttrades**](WorkforceManagementAPI#postWorkforcemanagementManagementunitWeekShifttrades) | Adds a shift trade |
| [**postWorkforcemanagementManagementunitWeekShifttradesSearch**](WorkforceManagementAPI#postWorkforcemanagementManagementunitWeekShifttradesSearch) | Searches for potential shift trade matches for the current agent |
| [**postWorkforcemanagementManagementunitWeekShifttradesStateBulk**](WorkforceManagementAPI#postWorkforcemanagementManagementunitWeekShifttradesStateBulk) | Updates the state of a batch of shift trades |
| [**postWorkforcemanagementManagementunitWorkplanCopy**](WorkforceManagementAPI#postWorkforcemanagementManagementunitWorkplanCopy) | Create a copy of work plan |
| [**postWorkforcemanagementManagementunitWorkplanValidate**](WorkforceManagementAPI#postWorkforcemanagementManagementunitWorkplanValidate) | Validate Work Plan |
| [**postWorkforcemanagementManagementunitWorkplanrotationCopy**](WorkforceManagementAPI#postWorkforcemanagementManagementunitWorkplanrotationCopy) | Create a copy of work plan rotation |
| [**postWorkforcemanagementManagementunitWorkplanrotations**](WorkforceManagementAPI#postWorkforcemanagementManagementunitWorkplanrotations) | Create a new work plan rotation |
| [**postWorkforcemanagementManagementunitWorkplans**](WorkforceManagementAPI#postWorkforcemanagementManagementunitWorkplans) | Create a new work plan |
| [**postWorkforcemanagementManagementunits**](WorkforceManagementAPI#postWorkforcemanagementManagementunits) | Add a management unit |
| [**postWorkforcemanagementNotificationsUpdate**](WorkforceManagementAPI#postWorkforcemanagementNotificationsUpdate) | Mark a list of notifications as read or unread |
| [**postWorkforcemanagementSchedules**](WorkforceManagementAPI#postWorkforcemanagementSchedules) | Get published schedule for the current user |
| [**postWorkforcemanagementSelfscheduleJobs**](WorkforceManagementAPI#postWorkforcemanagementSelfscheduleJobs) | Agent starts an async job to edit a shift request by updating the start time of one or more activities. |
| [**postWorkforcemanagementSelfscheduleOffersJobs**](WorkforceManagementAPI#postWorkforcemanagementSelfscheduleOffersJobs) | Agent starts async job to search for best time for offers |
| [**postWorkforcemanagementShifttradingTradeJobs**](WorkforceManagementAPI#postWorkforcemanagementShifttradingTradeJobs) | Updates a shift trade. This route can only be called by the initiating user |
| [**postWorkforcemanagementShifttradingTradeMatchJobs**](WorkforceManagementAPI#postWorkforcemanagementShifttradingTradeMatchJobs) | Matches a shift trade. This route can only be called by the receiving user |
| [**postWorkforcemanagementShifttradingTradeStateJobs**](WorkforceManagementAPI#postWorkforcemanagementShifttradingTradeStateJobs) | Update trade state by a user |
| [**postWorkforcemanagementShifttradingTradesJobs**](WorkforceManagementAPI#postWorkforcemanagementShifttradingTradesJobs) | Add a shift trade job |
| [**postWorkforcemanagementShifttradingTradesMineQueryJobs**](WorkforceManagementAPI#postWorkforcemanagementShifttradingTradesMineQueryJobs) | Retrieve all my shift trades where I am either the initiating or receiving user |
| [**postWorkforcemanagementTeamAdherenceHistorical**](WorkforceManagementAPI#postWorkforcemanagementTeamAdherenceHistorical) | Request a teams historical adherence report |
| [**postWorkforcemanagementTeamShrinkageJobs**](WorkforceManagementAPI#postWorkforcemanagementTeamShrinkageJobs) | Request a historical shrinkage report |
| [**postWorkforcemanagementTimeoffbalanceJobs**](WorkforceManagementAPI#postWorkforcemanagementTimeoffbalanceJobs) | Query time off balances for the current user for specified activity code and dates |
| [**postWorkforcemanagementTimeofflimitsAvailableQuery**](WorkforceManagementAPI#postWorkforcemanagementTimeofflimitsAvailableQuery) | Queries available time off for the current user |
| [**postWorkforcemanagementTimeoffrequests**](WorkforceManagementAPI#postWorkforcemanagementTimeoffrequests) | Create a time off request for the current user |
| [**postWorkforcemanagementTimeoffrequestsEstimate**](WorkforceManagementAPI#postWorkforcemanagementTimeoffrequestsEstimate) | Estimates available time off for current user |
| [**postWorkforcemanagementTimeoffrequestsIntegrationstatusQuery**](WorkforceManagementAPI#postWorkforcemanagementTimeoffrequestsIntegrationstatusQuery) | Retrieves integration statuses for a list of current user time off requests |
| [**postWorkforcemanagementUnavailabletimesQuery**](WorkforceManagementAPI#postWorkforcemanagementUnavailabletimesQuery) | Get agent unavailable times |
| [**postWorkforcemanagementUnavailabletimesValidationJobs**](WorkforceManagementAPI#postWorkforcemanagementUnavailabletimesValidationJobs) | Validates proposed changes to an agent&#39;s unavailable time spans against scheduling rules and constraints for a specific week |
| [**postWorkforcemanagementUsersActivity**](WorkforceManagementAPI#postWorkforcemanagementUsersActivity) | Get a list of UserScheduleAdherence records for the requested users |
| [**putWorkforcemanagementAgentIntegrationsHris**](WorkforceManagementAPI#putWorkforcemanagementAgentIntegrationsHris) | Update integrations for agent |
| [**putWorkforcemanagementBusinessunitTimeofflimitValues**](WorkforceManagementAPI#putWorkforcemanagementBusinessunitTimeofflimitValues) | Sets daily values for a date range of time-off limit object |
| [**putWorkforcemanagementManagementunitTimeofflimitValues**](WorkforceManagementAPI#putWorkforcemanagementManagementunitTimeofflimitValues) | Sets daily values for a date range of time off limit object |
| [**putWorkforcemanagementSchedulebidPreference**](WorkforceManagementAPI#putWorkforcemanagementSchedulebidPreference) | Update an agent&#39;s schedule set preference |
{: class="table-striped"}


## deleteWorkforcemanagementAdherenceAdjustment



> Void deleteWorkforcemanagementAdherenceAdjustment(adjustmentId)

Delete an adherence adjustment for the current user



Wraps DELETE /api/v2/workforcemanagement/adherence/adjustments/{adjustmentId}  

Requires ANY permissions: 

* wfm:agentAdherenceAdjustments:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let adjustmentId: String = "" // The ID of the adherence adjustment to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementAdherenceAdjustment(adjustmentId: adjustmentId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementAdherenceAdjustment was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **adjustmentId** | **String**| The ID of the adherence adjustment to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementAgentAdherenceAdjustment



> Void deleteWorkforcemanagementAgentAdherenceAdjustment(agentId, adjustmentId)

Delete an adherence adjustment for the requested agent



Wraps DELETE /api/v2/workforcemanagement/agents/{agentId}/adherence/adjustments/{adjustmentId}  

Requires ANY permissions: 

* wfm:adherenceAdjustments:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent
let adjustmentId: String = "" // The ID of the adherence adjustment

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementAgentAdherenceAdjustment(agentId: agentId, adjustmentId: adjustmentId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementAgentAdherenceAdjustment was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent | |
| **adjustmentId** | **String**| The ID of the adherence adjustment | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunit



> Void deleteWorkforcemanagementBusinessunit(businessUnitId)

Delete business unit

A business unit cannot be deleted if it contains one or more management units



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}  

Requires ANY permissions: 

* wfm:businessUnit:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit, or 'mine' for the business unit of the logged-in user.

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunit(businessUnitId: businessUnitId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunit was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit, or 'mine' for the business unit of the logged-in user. | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitActivitycode



> Void deleteWorkforcemanagementBusinessunitActivitycode(businessUnitId, activityCodeId)

Deletes an activity code



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/activitycodes/{activityCodeId}  

Requires ANY permissions: 

* wfm:activityCode:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit, or 'mine' for the business unit of the logged-in user.
let activityCodeId: String = "" // The ID of the activity code to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitActivitycode(businessUnitId: businessUnitId, activityCodeId: activityCodeId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitActivitycode was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit, or 'mine' for the business unit of the logged-in user. | |
| **activityCodeId** | **String**| The ID of the activity code to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk



> Void deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk(businessUnitId, adjustmentIds)

Delete adherence adjustments in bulk for a business unit



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/bulk  

Requires ANY permissions: 

* wfm:adherenceAdjustments:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let adjustmentIds: [String] = [""] // The IDs of the adherence adjustments to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk(businessUnitId: businessUnitId, adjustmentIds: adjustmentIds) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **adjustmentIds** | [**[String]**](String)| The IDs of the adherence adjustments to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode



> Void deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode(businessUnitId, reasonCodeId)

Delete an adherence adjustment reason code for a business unit



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/reasoncodes/{reasonCodeId}  

Requires ANY permissions: 

* wfm:adherenceAdjustmentsReasonCodes:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let reasonCodeId: String = "" // The ID of the reason code to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode(businessUnitId: businessUnitId, reasonCodeId: reasonCodeId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **reasonCodeId** | **String**| The ID of the reason code to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk



> Void deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk(businessUnitId, ids)

Delete adherence adjustment reason codes in bulk for a business unit



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/reasoncodes/bulk  

Requires ANY permissions: 

* wfm:adherenceAdjustmentsReasonCodes:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let ids: [String] = [""] // The IDs of the reason codes to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk(businessUnitId: businessUnitId, ids: ids) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **ids** | [**[String]**](String)| The IDs of the reason codes to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistory



> Void deleteWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistory(businessUnitId, capacityPlanId, beforeDateId)

Delete staffing group allocations history created for a capacity plan before the given date



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/{capacityPlanId}/staffinggroupallocationshistory  

Requires ANY permissions: 

* wfm:capacityPlan:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let capacityPlanId: String = "" // The ID of the capacity plan
let beforeDateId: Date = new Date(...) // The date to delete records that are created on or before this date in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistory(businessUnitId: businessUnitId, capacityPlanId: capacityPlanId, beforeDateId: beforeDateId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistory was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **capacityPlanId** | **String**| The ID of the capacity plan | |
| **beforeDateId** | **Date**| The date to delete records that are created on or before this date in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | [optional] |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitPlanninggroup



> Void deleteWorkforcemanagementBusinessunitPlanninggroup(businessUnitId, planningGroupId)

Deletes the planning group



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/planninggroups/{planningGroupId}  

Requires ANY permissions: 

* wfm:planningGroup:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit.
let planningGroupId: String = "" // The ID of a planning group to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitPlanninggroup(businessUnitId: businessUnitId, planningGroupId: planningGroupId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitPlanninggroup was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit. | |
| **planningGroupId** | **String**| The ID of a planning group to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitSchedulebid



> Void deleteWorkforcemanagementBusinessunitSchedulebid(businessUnitId, bidId)

Delete a schedule bid



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/{bidId}  

Requires ANY permissions: 

* wfm:scheduleBid:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the schedule bid

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitSchedulebid(businessUnitId: businessUnitId, bidId: bidId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitSchedulebid was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the schedule bid | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitSchedulebidGroup



> Void deleteWorkforcemanagementBusinessunitSchedulebidGroup(businessUnitId, bidId, bidGroupId)

Delete a schedule bid group by bid group Id



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/{bidId}/groups/{bidGroupId}  

Requires ANY permissions: 

* wfm:scheduleBidGroup:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the schedule bid associated with the bid groups
let bidGroupId: String = "" // Schedule Bid Group id

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitSchedulebidGroup(businessUnitId: businessUnitId, bidId: bidId, bidGroupId: bidGroupId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitSchedulebidGroup was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the schedule bid associated with the bid groups | |
| **bidGroupId** | **String**| Schedule Bid Group id | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitSchedulingRun



> Void deleteWorkforcemanagementBusinessunitSchedulingRun(businessUnitId, runId)

Cancel a scheduling run



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/scheduling/runs/{runId}  

Requires ANY permissions: 

* wfm:schedule:generate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let runId: String = "" // The ID of the schedule run

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitSchedulingRun(businessUnitId: businessUnitId, runId: runId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitSchedulingRun was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **runId** | **String**| The ID of the schedule run | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitServicegoaltemplate



> Void deleteWorkforcemanagementBusinessunitServicegoaltemplate(businessUnitId, serviceGoalTemplateId)

Delete a service goal template



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/servicegoaltemplates/{serviceGoalTemplateId}  

Requires ANY permissions: 

* wfm:serviceGoalTemplate:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit.
let serviceGoalTemplateId: String = "" // The ID of the service goal template to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitServicegoaltemplate(businessUnitId: businessUnitId, serviceGoalTemplateId: serviceGoalTemplateId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitServicegoaltemplate was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit. | |
| **serviceGoalTemplateId** | **String**| The ID of the service goal template to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitStaffinggroup



> Void deleteWorkforcemanagementBusinessunitStaffinggroup(businessUnitId, staffingGroupId)

Deletes a staffing group



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/staffinggroups/{staffingGroupId}  

Requires ANY permissions: 

* wfm:staffingGroup:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let staffingGroupId: String = "" // The ID of the staffing group to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitStaffinggroup(businessUnitId: businessUnitId, staffingGroupId: staffingGroupId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitStaffinggroup was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **staffingGroupId** | **String**| The ID of the staffing group to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitTimeofflimit



> Void deleteWorkforcemanagementBusinessunitTimeofflimit(businessUnitId, timeOffLimitId)

Deletes a time-off limit object



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}  

Requires ANY permissions: 

* wfm:timeOffLimit:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffLimitId: String = "" // The ID of the time-off limit object to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitTimeofflimit(businessUnitId: businessUnitId, timeOffLimitId: timeOffLimitId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitTimeofflimit was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffLimitId** | **String**| The ID of the time-off limit object to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitTimeoffplan



> Void deleteWorkforcemanagementBusinessunitTimeoffplan(businessUnitId, timeOffPlanId)

Deletes a time-off plan



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans/{timeOffPlanId}  

Requires ANY permissions: 

* wfm:timeOffPlan:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffPlanId: String = "" // The ID of the time-off plan to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitTimeoffplan(businessUnitId: businessUnitId, timeOffPlanId: timeOffPlanId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitTimeoffplan was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffPlanId** | **String**| The ID of the time-off plan to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitWeekSchedule



> [BuAsyncScheduleResponse](BuAsyncScheduleResponse) deleteWorkforcemanagementBusinessunitWeekSchedule(businessUnitId, weekId, scheduleId)

Delete a schedule



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}  

Requires ANY permissions: 

* wfm:schedule:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let scheduleId: String = "" // The ID of the schedule

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitWeekSchedule(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitWeekSchedule was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **scheduleId** | **String**| The ID of the schedule | |


### Return type

[**BuAsyncScheduleResponse**](BuAsyncScheduleResponse)


## deleteWorkforcemanagementBusinessunitWeekShorttermforecast



> Void deleteWorkforcemanagementBusinessunitWeekShorttermforecast(businessUnitId, weekDateId, forecastId)

Delete a short term forecast

Must not be tied to any schedules



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts/{forecastId}  

Requires ANY permissions: 

* wfm:shortTermForecast:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: Date = new Date(...) // The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let forecastId: String = "" // The ID of the forecast

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitWeekShorttermforecast(businessUnitId: businessUnitId, weekDateId: weekDateId, forecastId: forecastId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitWeekShorttermforecast was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **Date**| The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **forecastId** | **String**| The ID of the forecast | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitWorkplanbid



> Void deleteWorkforcemanagementBusinessunitWorkplanbid(businessUnitId, bidId)

Delete a work plan bid



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids/{bidId}  

Requires ANY permissions: 

* wfm:workPlanBid:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the work plan bid

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitWorkplanbid(businessUnitId: businessUnitId, bidId: bidId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitWorkplanbid was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the work plan bid | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementBusinessunitWorkplanbidGroup



> Void deleteWorkforcemanagementBusinessunitWorkplanbidGroup(businessUnitId, bidId, bidGroupId)

Delete a bid group by bid group Id



Wraps DELETE /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids/{bidId}/groups/{bidGroupId}  

Requires ANY permissions: 

* wfm:workPlanBidGroup:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The work plan bid id of the bid groups
let bidGroupId: String = "" // Work Plan Bid Group id

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitWorkplanbidGroup(businessUnitId: businessUnitId, bidId: bidId, bidGroupId: bidGroupId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementBusinessunitWorkplanbidGroup was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The work plan bid id of the bid groups | |
| **bidGroupId** | **String**| Work Plan Bid Group id | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementCalendarUrlIcs



> Void deleteWorkforcemanagementCalendarUrlIcs()

Disable generated calendar link for the current user



Wraps DELETE /api/v2/workforcemanagement/calendar/url/ics  

Requires ALL permissions: 

* wfm:agentSchedule:sync

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.deleteWorkforcemanagementCalendarUrlIcs() { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementCalendarUrlIcs was successful")
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementManagementunit



> Void deleteWorkforcemanagementManagementunit(managementUnitId)

Delete management unit



Wraps DELETE /api/v2/workforcemanagement/managementunits/{managementUnitId}  

Requires ANY permissions: 

* wfm:managementUnit:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementManagementunit(managementUnitId: managementUnitId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementManagementunit was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementManagementunitTimeofflimit



> Void deleteWorkforcemanagementManagementunitTimeofflimit(managementUnitId, timeOffLimitId)

Deletes a time off limit object. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId} instead



Wraps DELETE /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeofflimits/{timeOffLimitId}  

Requires ANY permissions: 

* wfm:timeOffLimit:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let timeOffLimitId: String = "" // The ID of the time off limit object to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementManagementunitTimeofflimit(managementUnitId: managementUnitId, timeOffLimitId: timeOffLimitId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementManagementunitTimeofflimit was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **timeOffLimitId** | **String**| The ID of the time off limit object to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementManagementunitTimeoffplan



> Void deleteWorkforcemanagementManagementunitTimeoffplan(managementUnitId, timeOffPlanId)

Deletes a time off plan. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans/{timeOffPlanId} instead



Wraps DELETE /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeoffplans/{timeOffPlanId}  

Requires ANY permissions: 

* wfm:timeOffPlan:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit
let timeOffPlanId: String = "" // The ID of the time off plan to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementManagementunitTimeoffplan(managementUnitId: managementUnitId, timeOffPlanId: timeOffPlanId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementManagementunitTimeoffplan was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |
| **timeOffPlanId** | **String**| The ID of the time off plan to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementManagementunitWorkplan



> Void deleteWorkforcemanagementManagementunitWorkplan(managementUnitId, workPlanId)

Delete a work plan



Wraps DELETE /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplans/{workPlanId}  

Requires ANY permissions: 

* wfm:workPlan:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let workPlanId: String = "" // The ID of the work plan to delete

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementManagementunitWorkplan(managementUnitId: managementUnitId, workPlanId: workPlanId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementManagementunitWorkplan was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **workPlanId** | **String**| The ID of the work plan to delete | |


### Return type

`nil` (empty response body)


## deleteWorkforcemanagementManagementunitWorkplanrotation



> Void deleteWorkforcemanagementManagementunitWorkplanrotation(managementUnitId, workPlanRotationId)

Delete a work plan rotation



Wraps DELETE /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplanrotations/{workPlanRotationId}  

Requires ANY permissions: 

* wfm:workPlanRotation:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let workPlanRotationId: String = "" // The ID of the work plan rotation to be deleted

// Code example
WorkforceManagementAPI.deleteWorkforcemanagementManagementunitWorkplanrotation(managementUnitId: managementUnitId, workPlanRotationId: workPlanRotationId) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.deleteWorkforcemanagementManagementunitWorkplanrotation was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **workPlanRotationId** | **String**| The ID of the work plan rotation to be deleted | |


### Return type

`nil` (empty response body)


## getWorkforcemanagementAdherence



> [[UserScheduleAdherence]](UserScheduleAdherence) getWorkforcemanagementAdherence(userId)

Get a list of UserScheduleAdherence records for the requested users



Wraps GET /api/v2/workforcemanagement/adherence  

Requires ANY permissions: 

* wfm:realtimeAdherence:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let userId: [String] = [""] // User Id(s) for which to fetch current schedule adherence information.  Min 1, Max of 100 userIds per request

// Code example
WorkforceManagementAPI.getWorkforcemanagementAdherence(userId: userId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAdherence was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **userId** | [**[String]**](String)| User Id(s) for which to fetch current schedule adherence information.  Min 1, Max of 100 userIds per request | |


### Return type

[**[UserScheduleAdherence]**](UserScheduleAdherence)


## getWorkforcemanagementAdherenceAdjustment



> [CurrentAgentAdherenceAdjustment](CurrentAgentAdherenceAdjustment) getWorkforcemanagementAdherenceAdjustment(adjustmentId)

Get an adherence adjustment for the current user



Wraps GET /api/v2/workforcemanagement/adherence/adjustments/{adjustmentId}  

Requires ANY permissions: 

* wfm:agentAdherenceAdjustments:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let adjustmentId: String = "" // The ID of the adherence adjustment

// Code example
WorkforceManagementAPI.getWorkforcemanagementAdherenceAdjustment(adjustmentId: adjustmentId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAdherenceAdjustment was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **adjustmentId** | **String**| The ID of the adherence adjustment | |


### Return type

[**CurrentAgentAdherenceAdjustment**](CurrentAgentAdherenceAdjustment)


## getWorkforcemanagementAdherenceExplanation



> [AdherenceExplanationResponse](AdherenceExplanationResponse) getWorkforcemanagementAdherenceExplanation(explanationId)

Get an adherence explanation for the current user



Wraps GET /api/v2/workforcemanagement/adherence/explanations/{explanationId}  

Requires ANY permissions: 

* wfm:agentAdherenceExplanation:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let explanationId: String = "" // The ID of the explanation to update

// Code example
WorkforceManagementAPI.getWorkforcemanagementAdherenceExplanation(explanationId: explanationId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAdherenceExplanation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **explanationId** | **String**| The ID of the explanation to update | |


### Return type

[**AdherenceExplanationResponse**](AdherenceExplanationResponse)


## getWorkforcemanagementAdherenceExplanationsJob



> [AdherenceExplanationJob](AdherenceExplanationJob) getWorkforcemanagementAdherenceExplanationsJob(jobId)

Query the status of an adherence explanation operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/adherence/explanations/jobs/{jobId}  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementAdherenceExplanationsJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAdherenceExplanationsJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the job | |


### Return type

[**AdherenceExplanationJob**](AdherenceExplanationJob)


## getWorkforcemanagementAdherenceHistoricalBulkJob



> [WfmHistoricalAdherenceBulkResponse](WfmHistoricalAdherenceBulkResponse) getWorkforcemanagementAdherenceHistoricalBulkJob(jobId)

Request to fetch the status of the historical adherence bulk job. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/adherence/historical/bulk/jobs/{jobId}  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // ID of the job to get

// Code example
WorkforceManagementAPI.getWorkforcemanagementAdherenceHistoricalBulkJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAdherenceHistoricalBulkJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| ID of the job to get | |


### Return type

[**WfmHistoricalAdherenceBulkResponse**](WfmHistoricalAdherenceBulkResponse)


## getWorkforcemanagementAdherenceHistoricalJob



> [WfmHistoricalAdherenceResponse](WfmHistoricalAdherenceResponse) getWorkforcemanagementAdherenceHistoricalJob(jobId)

Query the status of a historical adherence request operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/adherence/historical/jobs/{jobId}  

Requires ANY permissions: 

* wfm:historicalAdherence:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // jobId

// Code example
WorkforceManagementAPI.getWorkforcemanagementAdherenceHistoricalJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAdherenceHistoricalJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| jobId | |


### Return type

[**WfmHistoricalAdherenceResponse**](WfmHistoricalAdherenceResponse)


## getWorkforcemanagementAgentAdherenceAdjustment



> [AdherenceAdjustment](AdherenceAdjustment) getWorkforcemanagementAgentAdherenceAdjustment(agentId, adjustmentId)

Get an adherence adjustment for the requested agent



Wraps GET /api/v2/workforcemanagement/agents/{agentId}/adherence/adjustments/{adjustmentId}  

Requires ANY permissions: 

* wfm:adherenceAdjustments:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent
let adjustmentId: String = "" // The ID of the adherence adjustment

// Code example
WorkforceManagementAPI.getWorkforcemanagementAgentAdherenceAdjustment(agentId: agentId, adjustmentId: adjustmentId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAgentAdherenceAdjustment was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent | |
| **adjustmentId** | **String**| The ID of the adherence adjustment | |


### Return type

[**AdherenceAdjustment**](AdherenceAdjustment)


## getWorkforcemanagementAgentAdherenceExplanation



> [AdherenceExplanationResponse](AdherenceExplanationResponse) getWorkforcemanagementAgentAdherenceExplanation(agentId, explanationId)

Get an adherence explanation



Wraps GET /api/v2/workforcemanagement/agents/{agentId}/adherence/explanations/{explanationId}  

Requires ANY permissions: 

* wfm:adherenceExplanation:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent to query
let explanationId: String = "" // The ID of the explanation to update

// Code example
WorkforceManagementAPI.getWorkforcemanagementAgentAdherenceExplanation(agentId: agentId, explanationId: explanationId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAgentAdherenceExplanation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent to query | |
| **explanationId** | **String**| The ID of the explanation to update | |


### Return type

[**AdherenceExplanationResponse**](AdherenceExplanationResponse)


## getWorkforcemanagementAgentManagementunit



> [AgentManagementUnitReference](AgentManagementUnitReference) getWorkforcemanagementAgentManagementunit(agentId)

Get the management unit to which the agent belongs



Wraps GET /api/v2/workforcemanagement/agents/{agentId}/managementunit  

Requires ANY permissions: 

* wfm:agent:view
* wfm:publishedSchedule:view
* wfm:schedule:view
* coaching:appointment:add
* coaching:appointment:edit
* learning:assignment:add
* learning:assignment:reschedule

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent to look up

// Code example
WorkforceManagementAPI.getWorkforcemanagementAgentManagementunit(agentId: agentId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAgentManagementunit was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent to look up | |


### Return type

[**AgentManagementUnitReference**](AgentManagementUnitReference)


## getWorkforcemanagementAgentsMeAdherenceHistoricalJob



> [WfmAgentHistoricalAdherenceResponse](WfmAgentHistoricalAdherenceResponse) getWorkforcemanagementAgentsMeAdherenceHistoricalJob(jobId)

Request to fetch the status of the agent adherence job. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/agents/me/adherence/historical/jobs/{jobId}  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // ID of the job to get

// Code example
WorkforceManagementAPI.getWorkforcemanagementAgentsMeAdherenceHistoricalJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAgentsMeAdherenceHistoricalJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| ID of the job to get | |


### Return type

[**WfmAgentHistoricalAdherenceResponse**](WfmAgentHistoricalAdherenceResponse)


## getWorkforcemanagementAgentsMeManagementunit



> [AgentManagementUnitReference](AgentManagementUnitReference) getWorkforcemanagementAgentsMeManagementunit()

Get the management unit to which the currently logged in agent belongs



Wraps GET /api/v2/workforcemanagement/agents/me/managementunit  

Requires ANY permissions: 

* wfm:agentSchedule:view
* wfm:agentTimeOffRequest:submit
* wfm:activityCode:add
* wfm:activityCode:delete
* wfm:activityCode:edit
* wfm:activityCode:view
* wfm:agent:edit
* wfm:agent:view
* wfm:businessUnit:add
* wfm:businessUnit:delete
* wfm:businessUnit:edit
* wfm:businessUnit:view
* wfm:historicalAdherence:view
* wfm:intraday:view
* wfm:managementUnit:add
* wfm:managementUnit:delete
* wfm:managementUnit:edit
* wfm:managementUnit:view
* wfm:realtimeAdherence:view
* wfm:schedule:add
* wfm:schedule:delete
* wfm:schedule:edit
* wfm:schedule:generate
* wfm:schedule:view
* wfm:publishedSchedule:view
* wfm:serviceGoalTemplate:add
* wfm:serviceGoalTemplate:delete
* wfm:serviceGoalTemplate:edit
* wfm:serviceGoalTemplate:view
* wfm:planningGroup:add
* wfm:planningGroup:delete
* wfm:planningGroup:edit
* wfm:planningGroup:view
* wfm:shiftTradeRequest:edit
* wfm:shiftTradeRequest:view
* wfm:shortTermForecast:add
* wfm:shortTermForecast:delete
* wfm:shortTermForecast:edit
* wfm:shortTermForecast:view
* wfm:timeOffLimit:add
* wfm:timeOffLimit:delete
* wfm:timeOffLimit:edit
* wfm:timeOffLimit:view
* wfm:timeOffPlan:add
* wfm:timeOffPlan:delete
* wfm:timeOffPlan:edit
* wfm:timeOffPlan:view
* wfm:timeOffRequest:add
* wfm:timeOffRequest:edit
* wfm:timeOffRequest:view
* wfm:workPlan:add
* wfm:workPlan:delete
* wfm:workPlan:edit
* wfm:workPlan:view
* wfm:workPlanRotation:add
* wfm:workPlanRotation:delete
* wfm:workPlanRotation:edit
* wfm:workPlanRotation:view
* wfm:agentSchedulingPreferencesQuery:view
* wfm:agentSchedulingPreferences:edit
* wfm:agentSchedulingPreferencesSettings:view
* wfm:schedulingPreferencesQuery:view
* wfm:schedulingPreferencesSettings:view
* wfm:schedulingPreferencesSettings:edit
* wfm:schedulingPreferencesSchedulesQuery:view
* wfm:schedulingPreferencesSettingsQuery:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementAgentsMeManagementunit() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAgentsMeManagementunit was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**AgentManagementUnitReference**](AgentManagementUnitReference)


## getWorkforcemanagementAlternativeshiftsOffersJob



> [AlternativeShiftJobResponse](AlternativeShiftJobResponse) getWorkforcemanagementAlternativeshiftsOffersJob(jobId)

Query the status of an alternative shift offers operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/alternativeshifts/offers/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentAlternativeShift:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsOffersJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsOffersJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the job | |


### Return type

[**AlternativeShiftJobResponse**](AlternativeShiftJobResponse)


## getWorkforcemanagementAlternativeshiftsOffersSearchJob



> [AlternativeShiftJobResponse](AlternativeShiftJobResponse) getWorkforcemanagementAlternativeshiftsOffersSearchJob(jobId)

Query the status of an alternative shift search offers operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/alternativeshifts/offers/search/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentAlternativeShift:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsOffersSearchJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsOffersSearchJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the job | |


### Return type

[**AlternativeShiftJobResponse**](AlternativeShiftJobResponse)


## getWorkforcemanagementAlternativeshiftsSettings



> [AlternativeShiftBuSettingsResponse](AlternativeShiftBuSettingsResponse) getWorkforcemanagementAlternativeshiftsSettings()

Get alternative shifts settings from the current logged in agent’s business unit



Wraps GET /api/v2/workforcemanagement/alternativeshifts/settings  

Requires ANY permissions: 

* wfm:agentAlternativeShift:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsSettings() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsSettings was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**AlternativeShiftBuSettingsResponse**](AlternativeShiftBuSettingsResponse)


## getWorkforcemanagementAlternativeshiftsTrade



> [AlternativeShiftTradeResponse](AlternativeShiftTradeResponse) getWorkforcemanagementAlternativeshiftsTrade(tradeId)

Get my alternative shift trade by trade ID



Wraps GET /api/v2/workforcemanagement/alternativeshifts/trades/{tradeId}  

Requires ANY permissions: 

* wfm:agentAlternativeShift:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let tradeId: String = "" // The ID of the alternative shift trade

// Code example
WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsTrade(tradeId: tradeId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsTrade was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tradeId** | **String**| The ID of the alternative shift trade | |


### Return type

[**AlternativeShiftTradeResponse**](AlternativeShiftTradeResponse)


## getWorkforcemanagementAlternativeshiftsTrades



> [ListAlternativeShiftTradesResponse](ListAlternativeShiftTradesResponse) getWorkforcemanagementAlternativeshiftsTrades(forceAsync)

Get a list of my alternative shifts trades



Wraps GET /api/v2/workforcemanagement/alternativeshifts/trades  

Requires ANY permissions: 

* wfm:agentAlternativeShift:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes

// Code example
WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsTrades(forceAsync: forceAsync) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsTrades was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes | [optional] |


### Return type

[**ListAlternativeShiftTradesResponse**](ListAlternativeShiftTradesResponse)


## getWorkforcemanagementAlternativeshiftsTradesJob



> [AlternativeShiftJobResponse](AlternativeShiftJobResponse) getWorkforcemanagementAlternativeshiftsTradesJob(jobId)

Query the status of an alternative shift trades operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/alternativeshifts/trades/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentAlternativeShift:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsTradesJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsTradesJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the job | |


### Return type

[**AlternativeShiftJobResponse**](AlternativeShiftJobResponse)


## getWorkforcemanagementAlternativeshiftsTradesStateJob



> [AlternativeShiftJobResponse](AlternativeShiftJobResponse) getWorkforcemanagementAlternativeshiftsTradesStateJob(jobId)

Query the status of an alternative shift trade state operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/alternativeshifts/trades/state/jobs/{jobId}  

Requires ANY permissions: 

* wfm:alternativeShift:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsTradesStateJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementAlternativeshiftsTradesStateJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the job | |


### Return type

[**AlternativeShiftJobResponse**](AlternativeShiftJobResponse)


## getWorkforcemanagementBusinessunit



> [BusinessUnitResponse](BusinessUnitResponse) getWorkforcemanagementBusinessunit(businessUnitId, expand, includeSchedulingDefaultMessageSeverities)

Get business unit

Expanding \&quot;settings\&quot; will retrieve all settings.  All other expands will retrieve only the requested settings field(s).



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}  

Requires ANY permissions: 

* wfm:activityCode:add
* wfm:activityCode:delete
* wfm:activityCode:edit
* wfm:activityCode:view
* wfm:agent:edit
* wfm:agentSchedule:view
* wfm:agentTimeOffRequest:submit
* wfm:agent:view
* wfm:businessUnit:add
* wfm:businessUnit:delete
* wfm:businessUnit:edit
* wfm:businessUnit:view
* wfm:historicalAdherence:view
* wfm:shrinkage:view
* wfm:intraday:view
* wfm:managementUnit:add
* wfm:managementUnit:delete
* wfm:managementUnit:edit
* wfm:managementUnit:view
* wfm:publishedSchedule:view
* wfm:realtimeAdherence:view
* wfm:schedule:add
* wfm:schedule:delete
* wfm:schedule:edit
* wfm:schedule:generate
* wfm:schedule:view
* wfm:serviceGoalTemplate:add
* wfm:serviceGoalTemplate:delete
* wfm:serviceGoalTemplate:edit
* wfm:serviceGoalTemplate:view
* wfm:planningGroup:add
* wfm:planningGroup:delete
* wfm:planningGroup:edit
* wfm:planningGroup:view
* wfm:shiftTradeRequest:edit
* wfm:shiftTradeRequest:view
* wfm:agentShiftTradeRequest:participate
* wfm:shortTermForecast:add
* wfm:shortTermForecast:delete
* wfm:shortTermForecast:edit
* wfm:shortTermForecast:view
* wfm:staffingGroup:add
* wfm:staffingGroup:delete
* wfm:staffingGroup:edit
* wfm:staffingGroup:view
* wfm:timeOffRequest:add
* wfm:timeOffRequest:edit
* wfm:timeOffRequest:view
* wfm:timeOffLimit:add
* wfm:timeOffLimit:delete
* wfm:timeOffLimit:edit
* wfm:timeOffLimit:view
* wfm:timeOffPlan:add
* wfm:timeOffPlan:delete
* wfm:timeOffPlan:edit
* wfm:timeOffPlan:view
* wfm:timeOffRequest:add
* wfm:timeOffRequest:edit
* wfm:timeOffRequest:view
* wfm:workPlan:add
* wfm:workPlan:delete
* wfm:workPlan:edit
* wfm:workPlan:view
* wfm:workPlanRotation:add
* wfm:workPlanRotation:delete
* wfm:workPlanRotation:edit
* wfm:workPlanRotation:view
* coaching:appointment:add
* coaching:appointment:edit
* learning:assignment:add
* learning:assignment:reschedule
* wfm:agentSchedulingPreferencesQuery:view
* wfm:agentSchedulingPreferences:edit
* wfm:agentSchedulingPreferencesSettings:view
* wfm:schedulingPreferencesQuery:view
* wfm:schedulingPreferencesSettings:view
* wfm:schedulingPreferencesSettings:edit
* wfm:schedulingPreferencesSchedulesQuery:view
* wfm:schedulingPreferencesSettingsQuery:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit, or 'mine' for the business unit of the logged-in user.
let expand: [String] = [""] // Include to access additional data on the business unit
let includeSchedulingDefaultMessageSeverities: Bool = true // Whether to include scheduling default message severities

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunit(businessUnitId: businessUnitId, expand: expand, includeSchedulingDefaultMessageSeverities: includeSchedulingDefaultMessageSeverities) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunit was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit, or 'mine' for the business unit of the logged-in user. | |
| **expand** | [**[String]**](String)| Include to access additional data on the business unit | [optional]<br />**Values**: settings ("settings"), settingsTimezone ("settings.timeZone"), settingsStartdayofweek ("settings.startDayOfWeek"), settingsShorttermforecasting ("settings.shortTermForecasting"), settingsScheduling ("settings.scheduling"), settingsNotificationsScheduling ("settings.notifications.scheduling"), settingsLearning ("settings.learning"), settingsCoaching ("settings.coaching") |
| **includeSchedulingDefaultMessageSeverities** | **Bool**| Whether to include scheduling default message severities | [optional] |


### Return type

[**BusinessUnitResponse**](BusinessUnitResponse)


## getWorkforcemanagementBusinessunitActivitycode



> [BusinessUnitActivityCode](BusinessUnitActivityCode) getWorkforcemanagementBusinessunitActivitycode(businessUnitId, activityCodeId)

Get an activity code



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activitycodes/{activityCodeId}  

Requires ANY permissions: 

* wfm:activityCode:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit, or 'mine' for the business unit of the logged-in user.
let activityCodeId: String = "" // The ID of the activity code to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivitycode(businessUnitId: businessUnitId, activityCodeId: activityCodeId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivitycode was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit, or 'mine' for the business unit of the logged-in user. | |
| **activityCodeId** | **String**| The ID of the activity code to fetch | |


### Return type

[**BusinessUnitActivityCode**](BusinessUnitActivityCode)


## getWorkforcemanagementBusinessunitActivitycodes



> [BusinessUnitActivityCodeListing](BusinessUnitActivityCodeListing) getWorkforcemanagementBusinessunitActivitycodes(businessUnitId, forceDownloadService)

Get activity codes



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activitycodes  

Requires ANY permissions: 

* wfm:agentSchedule:view
* wfm:agentTimeOffRequest:submit
* wfm:activityCode:add
* wfm:activityCode:delete
* wfm:activityCode:edit
* wfm:activityCode:view
* wfm:agent:edit
* wfm:agent:view
* wfm:businessUnit:add
* wfm:businessUnit:delete
* wfm:businessUnit:edit
* wfm:businessUnit:view
* wfm:historicalAdherence:view
* wfm:shrinkage:view
* wfm:intraday:view
* wfm:managementUnit:add
* wfm:managementUnit:delete
* wfm:managementUnit:edit
* wfm:managementUnit:view
* wfm:realtimeAdherence:view
* wfm:schedule:add
* wfm:schedule:delete
* wfm:schedule:edit
* wfm:schedule:generate
* wfm:schedule:view
* wfm:publishedSchedule:view
* wfm:serviceGoalTemplate:add
* wfm:serviceGoalTemplate:delete
* wfm:serviceGoalTemplate:edit
* wfm:serviceGoalTemplate:view
* wfm:planningGroup:add
* wfm:planningGroup:delete
* wfm:planningGroup:edit
* wfm:planningGroup:view
* wfm:shiftTradeRequest:edit
* wfm:shiftTradeRequest:view
* wfm:shortTermForecast:add
* wfm:shortTermForecast:delete
* wfm:shortTermForecast:edit
* wfm:shortTermForecast:view
* wfm:timeOffLimit:add
* wfm:timeOffLimit:delete
* wfm:timeOffLimit:edit
* wfm:timeOffLimit:view
* wfm:timeOffPlan:add
* wfm:timeOffPlan:delete
* wfm:timeOffPlan:edit
* wfm:timeOffPlan:view
* wfm:timeOffRequest:add
* wfm:timeOffRequest:edit
* wfm:timeOffRequest:view
* wfm:workPlan:add
* wfm:workPlan:delete
* wfm:workPlan:edit
* wfm:workPlan:view
* wfm:workPlanRotation:add
* wfm:workPlanRotation:delete
* wfm:workPlanRotation:edit
* wfm:workPlanRotation:view
* wfm:agentSchedulingPreferencesQuery:view
* wfm:agentSchedulingPreferences:edit
* wfm:agentSchedulingPreferencesSettings:view
* wfm:schedulingPreferencesQuery:view
* wfm:schedulingPreferencesSettings:view
* wfm:schedulingPreferencesSettings:edit
* wfm:schedulingPreferencesSchedulesQuery:view
* wfm:schedulingPreferencesSettingsQuery:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit, or 'mine' for the business unit of the logged-in user.
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivitycodes(businessUnitId: businessUnitId, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivitycodes was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit, or 'mine' for the business unit of the logged-in user. | |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**BusinessUnitActivityCodeListing**](BusinessUnitActivityCodeListing)


## getWorkforcemanagementBusinessunitActivityplan



> [ActivityPlanResponse](ActivityPlanResponse) getWorkforcemanagementBusinessunitActivityplan(businessUnitId, activityPlanId)

Get an activity plan



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}  

Requires ANY permissions: 

* wfm:activityPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplan(businessUnitId: businessUnitId, activityPlanId: activityPlanId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplan was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan to fetch | |


### Return type

[**ActivityPlanResponse**](ActivityPlanResponse)


## getWorkforcemanagementBusinessunitActivityplanDeletionsJob



> [ActivityPlanJobResponse](ActivityPlanJobResponse) getWorkforcemanagementBusinessunitActivityplanDeletionsJob(businessUnitId, activityPlanId, jobId)

Gets an activity plan deletion job



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/deletions/jobs/{jobId}  

Requires ANY permissions: 

* wfm:activityPlanDeletionJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan associated with the deletion job
let jobId: String = "" // The ID of the activity plan deletion job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanDeletionsJob(businessUnitId: businessUnitId, activityPlanId: activityPlanId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanDeletionsJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan associated with the deletion job | |
| **jobId** | **String**| The ID of the activity plan deletion job | |


### Return type

[**ActivityPlanJobResponse**](ActivityPlanJobResponse)


## getWorkforcemanagementBusinessunitActivityplanJobs



> [ActivityPlanJobResponse](ActivityPlanJobResponse) getWorkforcemanagementBusinessunitActivityplanJobs(businessUnitId, activityPlanId)

Gets the latest job for an activity plan in the business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/jobs  

Requires ANY permissions: 

* wfm:activityPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan associated with the run job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanJobs(businessUnitId: businessUnitId, activityPlanId: activityPlanId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan associated with the run job | |


### Return type

[**ActivityPlanJobResponse**](ActivityPlanJobResponse)


## getWorkforcemanagementBusinessunitActivityplanOccurrence



> [ActivityPlanOccurrenceResponse](ActivityPlanOccurrenceResponse) getWorkforcemanagementBusinessunitActivityplanOccurrence(businessUnitId, activityPlanId, occurrenceId)

Get a specific occurrence for the activity plan



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/occurrences/{occurrenceId}  

Requires ANY permissions: 

* wfm:activityPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan
let occurrenceId: String = "" // The ID of the activity plan occurrence

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrence(businessUnitId: businessUnitId, activityPlanId: activityPlanId, occurrenceId: occurrenceId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrence was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan | |
| **occurrenceId** | **String**| The ID of the activity plan occurrence | |


### Return type

[**ActivityPlanOccurrenceResponse**](ActivityPlanOccurrenceResponse)


## getWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJob



> [ActivityPlanJobResponse](ActivityPlanJobResponse) getWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJob(businessUnitId, activityPlanId, occurrenceId, jobId)

Gets an occurrence deletion job



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/occurrences/{occurrenceId}/deletions/jobs/{jobId}  

Requires ANY permissions: 

* wfm:activityPlanOccurrenceDeletionJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan
let occurrenceId: String = "" // The ID of the activity plan occurrence
let jobId: String = "" // The ID of the activity plan occurrence deletion job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJob(businessUnitId: businessUnitId, activityPlanId: activityPlanId, occurrenceId: occurrenceId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan | |
| **occurrenceId** | **String**| The ID of the activity plan occurrence | |
| **jobId** | **String**| The ID of the activity plan occurrence deletion job | |


### Return type

[**ActivityPlanJobResponse**](ActivityPlanJobResponse)


## getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJob



> [ActivityPlanJobResponse](ActivityPlanJobResponse) getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJob(businessUnitId, activityPlanId, occurrenceId, sessionId, jobId)

Gets a session users deletion job



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/occurrences/{occurrenceId}/sessions/{sessionId}/users/deletions/jobs/{jobId}  

Requires ANY permissions: 

* wfm:activityPlanOccurrenceSessionUserDeletionJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan
let occurrenceId: String = "" // The ID of the activity plan occurrence
let sessionId: String = "" // The ID of the activity plan occurrence session
let jobId: String = "" // The ID of the activity plan occurrence session users deletion job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJob(businessUnitId: businessUnitId, activityPlanId: activityPlanId, occurrenceId: occurrenceId, sessionId: sessionId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan | |
| **occurrenceId** | **String**| The ID of the activity plan occurrence | |
| **sessionId** | **String**| The ID of the activity plan occurrence session | |
| **jobId** | **String**| The ID of the activity plan occurrence session users deletion job | |


### Return type

[**ActivityPlanJobResponse**](ActivityPlanJobResponse)


## getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJob



> [ActivityPlanJobResponse](ActivityPlanJobResponse) getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJob(businessUnitId, activityPlanId, occurrenceId, jobId)

Gets an activity plan sessions deletion job



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/occurrences/{occurrenceId}/sessions/deletions/jobs/{jobId}  

Requires ANY permissions: 

* wfm:activityPlanOccurrenceSessionDeletionJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan
let occurrenceId: String = "" // The ID of the activity plan occurrence
let jobId: String = "" // The ID of the activity plan sessions deletion job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJob(businessUnitId: businessUnitId, activityPlanId: activityPlanId, occurrenceId: occurrenceId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan | |
| **occurrenceId** | **String**| The ID of the activity plan occurrence | |
| **jobId** | **String**| The ID of the activity plan sessions deletion job | |


### Return type

[**ActivityPlanJobResponse**](ActivityPlanJobResponse)


## getWorkforcemanagementBusinessunitActivityplanOccurrences



> [ActivityPlanOccurrenceListing](ActivityPlanOccurrenceListing) getWorkforcemanagementBusinessunitActivityplanOccurrences(businessUnitId, activityPlanId)

Get all occurrences for an activity plan



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/occurrences  

Requires ANY permissions: 

* wfm:activityPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrences(businessUnitId: businessUnitId, activityPlanId: activityPlanId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrences was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan | |


### Return type

[**ActivityPlanOccurrenceListing**](ActivityPlanOccurrenceListing)


## getWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJob



> [ActivityPlanJobResponse](ActivityPlanJobResponse) getWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJob(businessUnitId, activityPlanId, jobId)

Gets an occurrences deletion job



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/occurrences/deletions/jobs/{jobId}  

Requires ANY permissions: 

* wfm:activityPlanOccurrenceDeletionJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan
let jobId: String = "" // The ID of the activity plan occurrences deletion job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJob(businessUnitId: businessUnitId, activityPlanId: activityPlanId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan | |
| **jobId** | **String**| The ID of the activity plan occurrences deletion job | |


### Return type

[**ActivityPlanJobResponse**](ActivityPlanJobResponse)


## getWorkforcemanagementBusinessunitActivityplanRunsJob



> [ActivityPlanJobResponse](ActivityPlanJobResponse) getWorkforcemanagementBusinessunitActivityplanRunsJob(businessUnitId, activityPlanId, jobId)

Gets an activity plan run job



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/runs/jobs/{jobId}  

Requires ANY permissions: 

* wfm:activityPlanRunJob:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan associated with the run job
let jobId: String = "" // The ID of the activity plan run job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanRunsJob(businessUnitId: businessUnitId, activityPlanId: activityPlanId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplanRunsJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan associated with the run job | |
| **jobId** | **String**| The ID of the activity plan run job | |


### Return type

[**ActivityPlanJobResponse**](ActivityPlanJobResponse)


## getWorkforcemanagementBusinessunitActivityplans



> [ActivityPlanListing](ActivityPlanListing) getWorkforcemanagementBusinessunitActivityplans(businessUnitId, state)

Get activity plans



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans  

Requires ANY permissions: 

* wfm:activityPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let state: WorkforceManagementAPI.State_getWorkforcemanagementBusinessunitActivityplans = WorkforceManagementAPI.State_getWorkforcemanagementBusinessunitActivityplans.enummember // Optionally filter by activity plan state

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplans(businessUnitId: businessUnitId, state: state) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplans was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **state** | **String**| Optionally filter by activity plan state | [optional]<br />**Values**: active ("Active"), inactive ("Inactive") |


### Return type

[**ActivityPlanListing**](ActivityPlanListing)


## getWorkforcemanagementBusinessunitActivityplansJobs



> [ActivityPlanJobListing](ActivityPlanJobListing) getWorkforcemanagementBusinessunitActivityplansJobs(businessUnitId)

Gets the latest job for all activity plans in the business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/jobs  

Requires ANY permissions: 

* wfm:activityPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplansJobs(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitActivityplansJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |


### Return type

[**ActivityPlanJobListing**](ActivityPlanJobListing)


## getWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk



> [AdherenceAdjustmentsListing](AdherenceAdjustmentsListing) getWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk(businessUnitId, adjustmentIds)

Get adherence adjustments in bulk by ID for a business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/bulk  

Requires ANY permissions: 

* wfm:adherenceAdjustments:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let adjustmentIds: [String] = [""] // The IDs of the adherence adjustments to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk(businessUnitId: businessUnitId, adjustmentIds: adjustmentIds) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **adjustmentIds** | [**[String]**](String)| The IDs of the adherence adjustments to fetch | |


### Return type

[**AdherenceAdjustmentsListing**](AdherenceAdjustmentsListing)


## getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJob



> [BuAdherenceAdjustmentsQueryJob](BuAdherenceAdjustmentsQueryJob) getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJob(businessUnitId, jobId)

Query the status of an async adherence adjustments query job. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/query/jobs/{jobId}  

Requires ANY permissions: 

* wfm:adherenceAdjustments:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let jobId: String = "" // The ID of the query job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJob(businessUnitId: businessUnitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **jobId** | **String**| The ID of the query job | |


### Return type

[**BuAdherenceAdjustmentsQueryJob**](BuAdherenceAdjustmentsQueryJob)


## getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs



> [BuAdherenceAdjustmentsQueryJobsReferenceListing](BuAdherenceAdjustmentsQueryJobsReferenceListing) getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs(businessUnitId)

Get query job history for the logged in user.



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/query/jobs  

Requires ANY permissions: 

* wfm:adherenceAdjustments:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |


### Return type

[**BuAdherenceAdjustmentsQueryJobsReferenceListing**](BuAdherenceAdjustmentsQueryJobsReferenceListing)


## getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode



> [AdherenceAdjustmentsReasonCode](AdherenceAdjustmentsReasonCode) getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode(businessUnitId, reasonCodeId)

Get an adherence adjustment reason code for a business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/reasoncodes/{reasonCodeId}  

Requires ANY permissions: 

* wfm:adherenceAdjustmentsReasonCodes:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let reasonCodeId: String = "" // The ID of the reason code to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode(businessUnitId: businessUnitId, reasonCodeId: reasonCodeId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **reasonCodeId** | **String**| The ID of the reason code to fetch | |


### Return type

[**AdherenceAdjustmentsReasonCode**](AdherenceAdjustmentsReasonCode)


## getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes



> [AdherenceAdjustmentsReasonCodesListing](AdherenceAdjustmentsReasonCodesListing) getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes(businessUnitId)

Get adherence adjustment reason codes for a business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/reasoncodes  

Requires ANY permissions: 

* wfm:adherenceAdjustmentsReasonCodes:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |


### Return type

[**AdherenceAdjustmentsReasonCodesListing**](AdherenceAdjustmentsReasonCodesListing)


## getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk



> [AdherenceAdjustmentsReasonCodesListing](AdherenceAdjustmentsReasonCodesListing) getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk(businessUnitId, ids)

Get adherence adjustment reason codes in bulk by ID for a business unit. This API can return deleted reason codes.



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/reasoncodes/bulk  

Requires ANY permissions: 

* wfm:adherenceAdjustmentsReasonCodes:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let ids: [String] = [""] // The IDs of the reason codes to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk(businessUnitId: businessUnitId, ids: ids) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **ids** | [**[String]**](String)| The IDs of the reason codes to fetch | |


### Return type

[**AdherenceAdjustmentsReasonCodesListing**](AdherenceAdjustmentsReasonCodesListing)


## getWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings



> [BuAdherenceAdjustmentsSettings](BuAdherenceAdjustmentsSettings) getWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings(businessUnitId)

Get adherence adjustments settings for a business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/settings  

Requires ANY permissions: 

* wfm:adherenceAdjustmentsSettings:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |


### Return type

[**BuAdherenceAdjustmentsSettings**](BuAdherenceAdjustmentsSettings)


## getWorkforcemanagementBusinessunitAlternativeshiftsSettings



> [AlternativeShiftBuSettingsResponse](AlternativeShiftBuSettingsResponse) getWorkforcemanagementBusinessunitAlternativeshiftsSettings(businessUnitId)

Get alternative shifts settings for a business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/alternativeshifts/settings  

Requires ANY permissions: 

* wfm:businessUnit:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitAlternativeshiftsSettings(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitAlternativeshiftsSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |


### Return type

[**AlternativeShiftBuSettingsResponse**](AlternativeShiftBuSettingsResponse)


## getWorkforcemanagementBusinessunitAlternativeshiftsTrade



> [AlternativeShiftTradeResponse](AlternativeShiftTradeResponse) getWorkforcemanagementBusinessunitAlternativeshiftsTrade(businessUnitId, tradeId)

Get an alternative shifts trade in a business unit for a given trade ID



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/alternativeshifts/trades/{tradeId}  

Requires ANY permissions: 

* wfm:alternativeShift:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let tradeId: String = "" // The ID of the alternative shift trade

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitAlternativeshiftsTrade(businessUnitId: businessUnitId, tradeId: tradeId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitAlternativeshiftsTrade was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **tradeId** | **String**| The ID of the alternative shift trade | |


### Return type

[**AlternativeShiftTradeResponse**](AlternativeShiftTradeResponse)


## getWorkforcemanagementBusinessunitAlternativeshiftsTradesSearchJob



> [BuAlternativeShiftJobResponse](BuAlternativeShiftJobResponse) getWorkforcemanagementBusinessunitAlternativeshiftsTradesSearchJob(businessUnitId, jobId)

Query the status of an alternative shift search trade operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/alternativeshifts/trades/search/jobs/{jobId}  

Requires ANY permissions: 

* wfm:alternativeShift:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitAlternativeshiftsTradesSearchJob(businessUnitId: businessUnitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitAlternativeshiftsTradesSearchJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **jobId** | **String**| The ID of the job | |


### Return type

[**BuAlternativeShiftJobResponse**](BuAlternativeShiftJobResponse)


## getWorkforcemanagementBusinessunitCapacityplan



> [CapacityPlanResponse](CapacityPlanResponse) getWorkforcemanagementBusinessunitCapacityplan(businessUnitId, capacityPlanId)

Get a capacity plan



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/{capacityPlanId}  

Requires ANY permissions: 

* wfm:capacityPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let capacityPlanId: String = "" // The ID of the capacity plan

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplan(businessUnitId: businessUnitId, capacityPlanId: capacityPlanId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplan was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **capacityPlanId** | **String**| The ID of the capacity plan | |


### Return type

[**CapacityPlanResponse**](CapacityPlanResponse)


## getWorkforcemanagementBusinessunitCapacityplanForecast



> [CapacityPlanForecastInputsResponse](CapacityPlanForecastInputsResponse) getWorkforcemanagementBusinessunitCapacityplanForecast(businessUnitId, capacityPlanId, granularity)

Get a capacity plan&#39;s forecast inputs



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/{capacityPlanId}/forecast  

Requires ANY permissions: 

* wfm:capacityPlanForecastInputs:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let capacityPlanId: String = "" // The ID of the capacity plan
let granularity: WorkforceManagementAPI.Granularity_getWorkforcemanagementBusinessunitCapacityplanForecast = WorkforceManagementAPI.Granularity_getWorkforcemanagementBusinessunitCapacityplanForecast.enummember // Granularity to access capacity plan forecast data, defaults to weekly

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplanForecast(businessUnitId: businessUnitId, capacityPlanId: capacityPlanId, granularity: granularity) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplanForecast was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **capacityPlanId** | **String**| The ID of the capacity plan | |
| **granularity** | **String**| Granularity to access capacity plan forecast data, defaults to weekly | [optional]<br />**Values**: weekly ("weekly"), monthly ("monthly") |


### Return type

[**CapacityPlanForecastInputsResponse**](CapacityPlanForecastInputsResponse)


## getWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations



> [CapacityPlanStaffingGroupAllocationsResponse](CapacityPlanStaffingGroupAllocationsResponse) getWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations(businessUnitId, capacityPlanId, granularity)

Get a capacity plan&#39;s staffing group allocations



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/{capacityPlanId}/staffinggroupallocations  

Requires ANY permissions: 

* wfm:capacityPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let capacityPlanId: String = "" // The ID of the capacity plan
let granularity: WorkforceManagementAPI.Granularity_getWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations = WorkforceManagementAPI.Granularity_getWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations.enummember // Granularity to access staffing group data, defaults to weekly

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations(businessUnitId: businessUnitId, capacityPlanId: capacityPlanId, granularity: granularity) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **capacityPlanId** | **String**| The ID of the capacity plan | |
| **granularity** | **String**| Granularity to access staffing group data, defaults to weekly | [optional]<br />**Values**: weekly ("weekly"), monthly ("monthly") |


### Return type

[**CapacityPlanStaffingGroupAllocationsResponse**](CapacityPlanStaffingGroupAllocationsResponse)


## getWorkforcemanagementBusinessunitCapacityplanStaffingrequirements



> [CapacityPlanStaffingRequirementResult](CapacityPlanStaffingRequirementResult) getWorkforcemanagementBusinessunitCapacityplanStaffingrequirements(businessUnitId, capacityPlanId)

Get a capacity plan&#39;s staffing requirements



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/{capacityPlanId}/staffingrequirements  

Requires ANY permissions: 

* wfm:capacityPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let capacityPlanId: String = "" // The ID of the capacity plan

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplanStaffingrequirements(businessUnitId: businessUnitId, capacityPlanId: capacityPlanId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplanStaffingrequirements was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **capacityPlanId** | **String**| The ID of the capacity plan | |


### Return type

[**CapacityPlanStaffingRequirementResult**](CapacityPlanStaffingRequirementResult)


## getWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecast



> [LongTermRequirementsResponse](LongTermRequirementsResponse) getWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecast(businessUnitId, weekDateId, forecastId, granularity)

Get the latest long term staffing requirements for a business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplanning/longtermrequirements/automaticbestmethod/weeks/{weekDateId}/forecasts/{forecastId}  

Requires ANY permissions: 

* wfm:longTermStaffing:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // 
let weekDateId: Date = new Date(...) // weekDateId of forecast, format yyyy-MM-dd. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let forecastId: String = "" // forecastId of forecast
let granularity: WorkforceManagementAPI.Granularity_getWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecast = WorkforceManagementAPI.Granularity_getWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecast.enummember // Granularity to access staffing requirements data, defaults to weekly

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecast(businessUnitId: businessUnitId, weekDateId: weekDateId, forecastId: forecastId, granularity: granularity) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecast was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**|  | |
| **weekDateId** | **Date**| weekDateId of forecast, format yyyy-MM-dd. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **forecastId** | **String**| forecastId of forecast | |
| **granularity** | **String**| Granularity to access staffing requirements data, defaults to weekly | [optional]<br />**Values**: weekly ("weekly"), monthly ("monthly") |


### Return type

[**LongTermRequirementsResponse**](LongTermRequirementsResponse)


## getWorkforcemanagementBusinessunitCapacityplans



> [CapacityPlansListResponse](CapacityPlansListResponse) getWorkforcemanagementBusinessunitCapacityplans(businessUnitId)

Get list of capacity plans for a business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans  

Requires ANY permissions: 

* wfm:capacityPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplans(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitCapacityplans was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |


### Return type

[**CapacityPlansListResponse**](CapacityPlansListResponse)


## getWorkforcemanagementBusinessunitDecisionmetricsJob



> [DecisionMetricsUpdateJobResponse](DecisionMetricsUpdateJobResponse) getWorkforcemanagementBusinessunitDecisionmetricsJob(businessUnitId, jobId)

Gets the status of the given job



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/decisionmetrics/jobs/{jobId}  

Requires ANY permissions: 

* wfm:decisionMetrics:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let jobId: String = "" // The ID of the update job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitDecisionmetricsJob(businessUnitId: businessUnitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitDecisionmetricsJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **jobId** | **String**| The ID of the update job | |


### Return type

[**DecisionMetricsUpdateJobResponse**](DecisionMetricsUpdateJobResponse)


## getWorkforcemanagementBusinessunitIntradayPlanninggroups



> [WfmIntradayPlanningGroupListing](WfmIntradayPlanningGroupListing) getWorkforcemanagementBusinessunitIntradayPlanninggroups(businessUnitId, date)

Get intraday planning groups for the given date



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/intraday/planninggroups  

Requires ANY permissions: 

* wfm:intraday:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let date: Date = new Date(...) // yyyy-MM-dd date string interpreted in the configured business unit time zone. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitIntradayPlanninggroups(businessUnitId: businessUnitId, date: date) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitIntradayPlanninggroups was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **date** | **Date**| yyyy-MM-dd date string interpreted in the configured business unit time zone. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |


### Return type

[**WfmIntradayPlanningGroupListing**](WfmIntradayPlanningGroupListing)


## getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJob



> [AggregatedSessionExportJobStatus](AggregatedSessionExportJobStatus) getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJob(businessUnitId, jobId)

Get status of the session export job



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/mainforecast/continuousforecast/session/export/forecast/jobs/{jobId}  

Requires ALL permissions: 

* wfm:mainForecastExportForecast:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let jobId: String = "" // The job ID

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJob(businessUnitId: businessUnitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **jobId** | **String**| The job ID | |


### Return type

[**AggregatedSessionExportJobStatus**](AggregatedSessionExportJobStatus)


## getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJob



> [AggregatedHistoricalExportJobStatus](AggregatedHistoricalExportJobStatus) getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJob(businessUnitId, jobId)

Get status of the historical export job



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/mainforecast/continuousforecast/session/export/historical/jobs/{jobId}  

Requires ALL permissions: 

* wfm:mainForecastExportHistorical:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let jobId: String = "" // The job ID

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJob(businessUnitId: businessUnitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **jobId** | **String**| The job ID | |


### Return type

[**AggregatedHistoricalExportJobStatus**](AggregatedHistoricalExportJobStatus)


## getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJob



> [AggregatedSnapshotExportJobStatus](AggregatedSnapshotExportJobStatus) getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJob(businessUnitId, jobId)

Get status of the snapshot export job



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/mainforecast/continuousforecast/session/export/snapshot/jobs/{jobId}  

Requires ALL permissions: 

* wfm:mainForecastExportSnapshot:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let jobId: String = "" // The job ID

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJob(businessUnitId: businessUnitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **jobId** | **String**| The job ID | |


### Return type

[**AggregatedSnapshotExportJobStatus**](AggregatedSnapshotExportJobStatus)


## getWorkforcemanagementBusinessunitManagementunits



> [ManagementUnitListing](ManagementUnitListing) getWorkforcemanagementBusinessunitManagementunits(businessUnitId, feature, divisionId)

Get all authorized management units in the business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/managementunits  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit, or 'mine' for the business unit of the logged-in user.
let feature: WorkforceManagementAPI.Feature_getWorkforcemanagementBusinessunitManagementunits = WorkforceManagementAPI.Feature_getWorkforcemanagementBusinessunitManagementunits.enummember // If specified, the list of management units for which the user is authorized to use the requested feature will be returned
let divisionId: String = "" // If specified, the list of management units belonging to the specified division will be returned

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitManagementunits(businessUnitId: businessUnitId, feature: feature, divisionId: divisionId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitManagementunits was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit, or 'mine' for the business unit of the logged-in user. | |
| **feature** | **String**| If specified, the list of management units for which the user is authorized to use the requested feature will be returned | [optional]<br />**Values**: agentHistoricalAdherence ("AgentHistoricalAdherence"), agentHistoricalAdherenceConformance ("AgentHistoricalAdherenceConformance"), agentSchedule ("AgentSchedule"), agentAdherenceAdjustments ("AgentAdherenceAdjustments"), agentTimeOffRequest ("AgentTimeOffRequest"), agentWorkPlanBid ("AgentWorkPlanBid"), agentScheduleBid ("AgentScheduleBid"), agentScheduleChangeConstraint ("AgentScheduleChangeConstraint"), agentShiftActivityRule ("AgentShiftActivityRule"), agentShiftTrade ("AgentShiftTrade"), alternativeShift ("AlternativeShift"), coaching ("Coaching"), learning ("Learning"), agentUnavailableTimes ("AgentUnavailableTimes"), agentSelfScheduleJob ("AgentSelfScheduleJob"), agentSelfScheduleOffers ("AgentSelfScheduleOffers"), agentSelfScheduleQuery ("AgentSelfScheduleQuery"), agentSelfScheduleActivityMove ("AgentSelfScheduleActivityMove"), selfScheduleSettings ("SelfScheduleSettings"), agentSelfScheduleSettings ("AgentSelfScheduleSettings"), agentOpportunitiesQuery ("AgentOpportunitiesQuery"), agentOpportunitiesEnrollments ("AgentOpportunitiesEnrollments"), agentOpportunitiesEnrollmentsStatuses ("AgentOpportunitiesEnrollmentsStatuses"), agentOpportunitySettings ("AgentOpportunitySettings"), agentSchedulingPreferencesQuery ("AgentSchedulingPreferencesQuery"), agentSchedulingPreferences ("AgentSchedulingPreferences"), agentSchedulingPreferencesSettings ("AgentSchedulingPreferencesSettings"), activityCodes ("ActivityCodes"), activityPlans ("ActivityPlans"), activityPlanDeletionJob ("ActivityPlanDeletionJob"), activityPlanOccurrenceDeletionJob ("ActivityPlanOccurrenceDeletionJob"), activityPlanOccurrenceRunJob ("ActivityPlanOccurrenceRunJob"), activityPlanOccurrenceSessionDeletionJob ("ActivityPlanOccurrenceSessionDeletionJob"), activityPlanOccurrenceSessionUsersDeletionJob ("ActivityPlanOccurrenceSessionUsersDeletionJob"), activityPlanSessionCreateJob ("ActivityPlanSessionCreateJob"), activityPlanSessionEditJob ("ActivityPlanSessionEditJob"), activityPlanSummary ("ActivityPlanSummary"), activityPlanRuleQuery ("ActivityPlanRuleQuery"), activityPlanRunJob ("ActivityPlanRunJob"), adherenceAdjustmentsSettings ("AdherenceAdjustmentsSettings"), adherenceAdjustmentsReasonCodes ("AdherenceAdjustmentsReasonCodes"), adherenceAdjustments ("AdherenceAdjustments"), unavailableTimes ("UnavailableTimes"), agents ("Agents"), buActivityCodes ("BuActivityCodes"), businessUnits ("BusinessUnits"), capacityPlan ("CapacityPlan"), capacityPlanForecast ("CapacityPlanForecast"), capacityPlanForecastInputs ("CapacityPlanForecastInputs"), capacityPlanPerformancePrediction ("CapacityPlanPerformancePrediction"), continuousForecast ("ContinuousForecast"), mainForecastDiagnostics ("MainForecastDiagnostics"), predictionsForecastingScenarioJobs ("PredictionsForecastingScenarioJobs"), predictionsForecastingScenarios ("PredictionsForecastingScenarios"), historicalAdherence ("HistoricalAdherence"), historicalShrinkage ("HistoricalShrinkage"), intradayMonitoring ("IntradayMonitoring"), buIntradayMonitoring ("BuIntradayMonitoring"), managementUnits ("ManagementUnits"), realTimeAdherence ("RealTimeAdherence"), schedules ("Schedules"), buSchedules ("BuSchedules"), serviceGoalTemplates ("ServiceGoalTemplates"), planningGroups ("PlanningGroups"), planningGroupsRoutePathsActuals ("PlanningGroupsRoutePathsActuals"), longTermStaffing ("LongTermStaffing"), shiftTrading ("ShiftTrading"), shortTermForecasts ("ShortTermForecasts"), buShortTermForecasts ("BuShortTermForecasts"), staffingGroups ("StaffingGroups"), timeOffPlans ("TimeOffPlans"), timeOffRequests ("TimeOffRequests"), timeOffLimits ("TimeOffLimits"), workPlanBids ("WorkPlanBids"), workPlanBidGroups ("WorkPlanBidGroups"), workPlanRotations ("WorkPlanRotations"), workPlans ("WorkPlans"), scheduleBid ("ScheduleBid"), scheduleBidGroup ("ScheduleBidGroup"), scheduleChangeConstraint ("ScheduleChangeConstraint"), scheduleChangeConstraintBulk ("ScheduleChangeConstraintBulk"), scheduleChangeConstraintListing ("ScheduleChangeConstraintListing"), scheduleChangeConstraintWorkPlans ("ScheduleChangeConstraintWorkPlans"), shiftActivityRule ("ShiftActivityRule"), shiftActivityRuleBulk ("ShiftActivityRuleBulk"), shiftActivityRuleListing ("ShiftActivityRuleListing"), shiftActivityRuleWorkPlans ("ShiftActivityRuleWorkPlans"), opportunities ("Opportunities"), opportunitySettings ("OpportunitySettings"), opportunitiesQuery ("OpportunitiesQuery"), opportunitiesEnrollmentsQuery ("OpportunitiesEnrollmentsQuery"), opportunitiesExternalActivitiesQuery ("OpportunitiesExternalActivitiesQuery"), opportunitiesStatuses ("OpportunitiesStatuses"), opportunitiesEnrollmentsStatuses ("OpportunitiesEnrollmentsStatuses"), schedulingPreferencesQuery ("SchedulingPreferencesQuery"), schedulingPreferencesSettings ("SchedulingPreferencesSettings"), schedulingPreferencesSchedulesQuery ("SchedulingPreferencesSchedulesQuery"), schedulingPreferencesSettingsQuery ("SchedulingPreferencesSettingsQuery"), decisionMetrics ("DecisionMetrics") |
| **divisionId** | **String**| If specified, the list of management units belonging to the specified division will be returned | [optional] |


### Return type

[**ManagementUnitListing**](ManagementUnitListing)


## getWorkforcemanagementBusinessunitMinimumstaffingSettings



> [MinimumStaffingResponse](MinimumStaffingResponse) getWorkforcemanagementBusinessunitMinimumstaffingSettings(businessUnitId)

Get minimum staffing settings for a business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/minimumstaffing/settings  

Requires ANY permissions: 

* wfm:minimumStaffingSettings:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitMinimumstaffingSettings(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitMinimumstaffingSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |


### Return type

[**MinimumStaffingResponse**](MinimumStaffingResponse)


## getWorkforcemanagementBusinessunitOpportunity



> [OpportunityResultWithAgentIds](OpportunityResultWithAgentIds) getWorkforcemanagementBusinessunitOpportunity(businessUnitId, opportunityId, expand)

Get opportunity details



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/opportunities/{opportunityId}  

Requires ANY permissions: 

* wfm:opportunity:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let opportunityId: String = "" // The ID of the opportunity
let expand: WorkforceManagementAPI.Expand_getWorkforcemanagementBusinessunitOpportunity = WorkforceManagementAPI.Expand_getWorkforcemanagementBusinessunitOpportunity.enummember // List of resources to expand

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitOpportunity(businessUnitId: businessUnitId, opportunityId: opportunityId, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitOpportunity was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **opportunityId** | **String**| The ID of the opportunity | |
| **expand** | **String**| List of resources to expand | [optional]<br />**Values**: agentids ("agentIds") |


### Return type

[**OpportunityResultWithAgentIds**](OpportunityResultWithAgentIds)


## getWorkforcemanagementBusinessunitPlanninggroup



> [PlanningGroup](PlanningGroup) getWorkforcemanagementBusinessunitPlanninggroup(businessUnitId, planningGroupId)

Get a planning group



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/planninggroups/{planningGroupId}  

Requires ANY permissions: 

* wfm:planningGroup:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit.
let planningGroupId: String = "" // The ID of a planning group to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitPlanninggroup(businessUnitId: businessUnitId, planningGroupId: planningGroupId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitPlanninggroup was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit. | |
| **planningGroupId** | **String**| The ID of a planning group to fetch | |


### Return type

[**PlanningGroup**](PlanningGroup)


## getWorkforcemanagementBusinessunitPlanninggroups



> [PlanningGroupList](PlanningGroupList) getWorkforcemanagementBusinessunitPlanninggroups(businessUnitId)

Gets list of planning groups



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/planninggroups  

Requires ANY permissions: 

* wfm:planningGroup:view
* wfm:shortTermForecast:view
* wfm:intraday:view
* wfm:agent:view
* wfm:schedule:view
* wfm:publishedSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit.

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitPlanninggroups(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitPlanninggroups was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit. | |


### Return type

[**PlanningGroupList**](PlanningGroupList)


## getWorkforcemanagementBusinessunitSchedulebid



> [ScheduleBid](ScheduleBid) getWorkforcemanagementBusinessunitSchedulebid(businessUnitId, bidId)

Get a schedule bid



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/{bidId}  

Requires ANY permissions: 

* wfm:scheduleBid:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the schedule bid

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulebid(businessUnitId: businessUnitId, bidId: bidId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulebid was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the schedule bid | |


### Return type

[**ScheduleBid**](ScheduleBid)


## getWorkforcemanagementBusinessunitSchedulebidGroup



> [ScheduleBidGroupResponse](ScheduleBidGroupResponse) getWorkforcemanagementBusinessunitSchedulebidGroup(businessUnitId, bidId, bidGroupId)

Get a schedule bid group



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/{bidId}/groups/{bidGroupId}  

Requires ANY permissions: 

* wfm:scheduleBidGroup:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the schedule bid associated with the bid groups
let bidGroupId: String = "" // Schedule Bid Group id

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulebidGroup(businessUnitId: businessUnitId, bidId: bidId, bidGroupId: bidGroupId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulebidGroup was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the schedule bid associated with the bid groups | |
| **bidGroupId** | **String**| Schedule Bid Group id | |


### Return type

[**ScheduleBidGroupResponse**](ScheduleBidGroupResponse)


## getWorkforcemanagementBusinessunitSchedulebidGroupPreferences



> [AdminAgentScheduleBidPreferenceResponse](AdminAgentScheduleBidPreferenceResponse) getWorkforcemanagementBusinessunitSchedulebidGroupPreferences(businessUnitId, bidId, bidGroupId, forceDownloadService, expand)

Get agents schedule bid preferences for a bid group



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/{bidId}/groups/{bidGroupId}/preferences  

Requires ANY permissions: 

* wfm:scheduleBidGroup:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the schedule bid associated with the bid groups
let bidGroupId: String = "" // The ID of the schedule bid group
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes
let expand: [String] = [""] // Include to fetch agents' preferences with priorities

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulebidGroupPreferences(businessUnitId: businessUnitId, bidId: bidId, bidGroupId: bidGroupId, forceDownloadService: forceDownloadService, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulebidGroupPreferences was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the schedule bid associated with the bid groups | |
| **bidGroupId** | **String**| The ID of the schedule bid group | |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |
| **expand** | [**[String]**](String)| Include to fetch agents' preferences with priorities | [optional]<br />**Values**: agentsschedulebidpreferencesAgentschedulebidpreferencepriorities ("agentsScheduleBidPreferences.agentScheduleBidPreferencePriorities") |


### Return type

[**AdminAgentScheduleBidPreferenceResponse**](AdminAgentScheduleBidPreferenceResponse)


## getWorkforcemanagementBusinessunitSchedulebidGroupsSummary



> [ScheduleBidGroupSummaryList](ScheduleBidGroupSummaryList) getWorkforcemanagementBusinessunitSchedulebidGroupsSummary(businessUnitId, bidId)

Get summary of bid groups that belong to a schedule bid



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/{bidId}/groups/summary  

Requires ANY permissions: 

* wfm:scheduleBidGroup:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the schedule bid associated with the bid groups

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulebidGroupsSummary(businessUnitId: businessUnitId, bidId: bidId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulebidGroupsSummary was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the schedule bid associated with the bid groups | |


### Return type

[**ScheduleBidGroupSummaryList**](ScheduleBidGroupSummaryList)


## getWorkforcemanagementBusinessunitSchedulebids



> [ScheduleBidListResponse](ScheduleBidListResponse) getWorkforcemanagementBusinessunitSchedulebids(businessUnitId)

Get list of schedule bids



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids  

Requires ANY permissions: 

* wfm:scheduleBid:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulebids(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulebids was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |


### Return type

[**ScheduleBidListResponse**](ScheduleBidListResponse)


## getWorkforcemanagementBusinessunitSchedulerSettings



> [BuSchedulerSettingsResponse](BuSchedulerSettingsResponse) getWorkforcemanagementBusinessunitSchedulerSettings(businessUnitId)

Get scheduler settings for a business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/scheduler/settings  

Requires ANY permissions: 

* wfm:schedulerSettings:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulerSettings(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulerSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |


### Return type

[**BuSchedulerSettingsResponse**](BuSchedulerSettingsResponse)


## getWorkforcemanagementBusinessunitSchedulingRun



> [BuScheduleRun](BuScheduleRun) getWorkforcemanagementBusinessunitSchedulingRun(businessUnitId, runId)

Get a scheduling run



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/scheduling/runs/{runId}  

Requires ANY permissions: 

* wfm:schedule:generate
* wfm:schedule:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let runId: String = "" // The ID of the schedule run

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulingRun(businessUnitId: businessUnitId, runId: runId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulingRun was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **runId** | **String**| The ID of the schedule run | |


### Return type

[**BuScheduleRun**](BuScheduleRun)


## getWorkforcemanagementBusinessunitSchedulingRunResult



> [BuRescheduleResult](BuRescheduleResult) getWorkforcemanagementBusinessunitSchedulingRunResult(businessUnitId, runId, managementUnitIds, expand)

Get the result of a rescheduling operation



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/scheduling/runs/{runId}/result  

Requires ANY permissions: 

* wfm:schedule:edit
* wfm:schedule:generate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let runId: String = "" // The ID of the schedule run
let managementUnitIds: [String] = [""] // The IDs of the management units for which to fetch the reschedule results
let expand: [String] = [""] // The fields to expand. Omitting will return an empty response

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulingRunResult(businessUnitId: businessUnitId, runId: runId, managementUnitIds: managementUnitIds, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulingRunResult was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **runId** | **String**| The ID of the schedule run | |
| **managementUnitIds** | [**[String]**](String)| The IDs of the management units for which to fetch the reschedule results | |
| **expand** | [**[String]**](String)| The fields to expand. Omitting will return an empty response |<br />**Values**: headcountforecast ("headcountForecast"), generationresults ("generationResults"), agentschedules ("agentSchedules") |


### Return type

[**BuRescheduleResult**](BuRescheduleResult)


## getWorkforcemanagementBusinessunitSchedulingRuns



> [BuScheduleRunListing](BuScheduleRunListing) getWorkforcemanagementBusinessunitSchedulingRuns(businessUnitId)

Get the list of scheduling runs



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/scheduling/runs  

Requires ANY permissions: 

* wfm:schedule:generate
* wfm:schedule:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulingRuns(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitSchedulingRuns was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |


### Return type

[**BuScheduleRunListing**](BuScheduleRunListing)


## getWorkforcemanagementBusinessunitServicegoaltemplate



> [ServiceGoalTemplate](ServiceGoalTemplate) getWorkforcemanagementBusinessunitServicegoaltemplate(businessUnitId, serviceGoalTemplateId, expand)

Get a service goal template



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/servicegoaltemplates/{serviceGoalTemplateId}  

Requires ANY permissions: 

* wfm:serviceGoalTemplate:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit.
let serviceGoalTemplateId: String = "" // The ID of a service goal template to fetch
let expand: [String] = [""] // Include to access additional data on the service goal template

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitServicegoaltemplate(businessUnitId: businessUnitId, serviceGoalTemplateId: serviceGoalTemplateId, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitServicegoaltemplate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit. | |
| **serviceGoalTemplateId** | **String**| The ID of a service goal template to fetch | |
| **expand** | [**[String]**](String)| Include to access additional data on the service goal template | [optional]<br />**Values**: impactoverride ("impactOverride") |


### Return type

[**ServiceGoalTemplate**](ServiceGoalTemplate)


## getWorkforcemanagementBusinessunitServicegoaltemplates



> [ServiceGoalTemplateList](ServiceGoalTemplateList) getWorkforcemanagementBusinessunitServicegoaltemplates(businessUnitId, expand)

Gets list of service goal templates



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/servicegoaltemplates  

Requires ANY permissions: 

* wfm:serviceGoalTemplate:view
* wfm:planningGroup:view
* wfm:shortTermForecast:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit.
let expand: [String] = [""] // Include to access additional data on the service goal template

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitServicegoaltemplates(businessUnitId: businessUnitId, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitServicegoaltemplates was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit. | |
| **expand** | [**[String]**](String)| Include to access additional data on the service goal template | [optional]<br />**Values**: impactoverride ("impactOverride") |


### Return type

[**ServiceGoalTemplateList**](ServiceGoalTemplateList)


## getWorkforcemanagementBusinessunitShifttradingTradesEvaluateJob



> [ShiftTradeEvaluateTradesBuJobResponse](ShiftTradeEvaluateTradesBuJobResponse) getWorkforcemanagementBusinessunitShifttradingTradesEvaluateJob(businessUnitId, jobId)

View results of the evaluate shift trades in a management unit per week operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/shifttrading/trades/evaluate/jobs/{jobId}  

Requires ANY permissions: 

* wfm:shiftTradeRequest:view
* wfm:shiftTradeRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitShifttradingTradesEvaluateJob(businessUnitId: businessUnitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitShifttradingTradesEvaluateJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **jobId** | **String**| The ID of the job | |


### Return type

[**ShiftTradeEvaluateTradesBuJobResponse**](ShiftTradeEvaluateTradesBuJobResponse)


## getWorkforcemanagementBusinessunitShifttradingTradesQueryJob



> [ShiftTradeQueryTradesBuJobResponse](ShiftTradeQueryTradesBuJobResponse) getWorkforcemanagementBusinessunitShifttradingTradesQueryJob(businessUnitId, jobId)

View results of the query shift trades in a management unit per user operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/shifttrading/trades/query/jobs/{jobId}  

Requires ANY permissions: 

* wfm:shiftTradeRequest:view
* wfm:shiftTradeRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitShifttradingTradesQueryJob(businessUnitId: businessUnitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitShifttradingTradesQueryJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **jobId** | **String**| The ID of the job | |


### Return type

[**ShiftTradeQueryTradesBuJobResponse**](ShiftTradeQueryTradesBuJobResponse)


## getWorkforcemanagementBusinessunitShifttradingTradesStateBulkJob



> [ShiftTradeBulkUpdateTradeStateBuJobResponse](ShiftTradeBulkUpdateTradeStateBuJobResponse) getWorkforcemanagementBusinessunitShifttradingTradesStateBulkJob(businessUnitId, jobId)

View results of bulk update trades states operation. Only the user who started the operation can query the status.

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/shifttrading/trades/state/bulk/jobs/{jobId}  

Requires ANY permissions: 

* wfm:shiftTradeRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitShifttradingTradesStateBulkJob(businessUnitId: businessUnitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitShifttradingTradesStateBulkJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **jobId** | **String**| The ID of the job | |


### Return type

[**ShiftTradeBulkUpdateTradeStateBuJobResponse**](ShiftTradeBulkUpdateTradeStateBuJobResponse)


## getWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJob



> [ShiftTradeSearchUnmatchedTradesBuJobResponse](ShiftTradeSearchUnmatchedTradesBuJobResponse) getWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJob(businessUnitId, jobId)

View result of potential shift trade matches for the current user. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/shifttrading/unmatched/search/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJob(businessUnitId: businessUnitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **jobId** | **String**| The ID of the job | |


### Return type

[**ShiftTradeSearchUnmatchedTradesBuJobResponse**](ShiftTradeSearchUnmatchedTradesBuJobResponse)


## getWorkforcemanagementBusinessunitShifttradingWeeksSummaryJob



> [ShiftTradeQueryWeekSummariesBuJobResponse](ShiftTradeQueryWeekSummariesBuJobResponse) getWorkforcemanagementBusinessunitShifttradingWeeksSummaryJob(businessUnitId, jobId)

View results of the retrieve the summary of shift trades in a matched state per week operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/shifttrading/weeks/summary/jobs/{jobId}  

Requires ANY permissions: 

* wfm:shiftTradeRequest:view
* wfm:shiftTradeRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitShifttradingWeeksSummaryJob(businessUnitId: businessUnitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitShifttradingWeeksSummaryJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **jobId** | **String**| The ID of the job | |


### Return type

[**ShiftTradeQueryWeekSummariesBuJobResponse**](ShiftTradeQueryWeekSummariesBuJobResponse)


## getWorkforcemanagementBusinessunitStaffinggroup



> [StaffingGroupResponse](StaffingGroupResponse) getWorkforcemanagementBusinessunitStaffinggroup(businessUnitId, staffingGroupId)

Gets a staffing group



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/staffinggroups/{staffingGroupId}  

Requires ANY permissions: 

* wfm:staffingGroup:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let staffingGroupId: String = "" // The ID of the staffing group to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitStaffinggroup(businessUnitId: businessUnitId, staffingGroupId: staffingGroupId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitStaffinggroup was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **staffingGroupId** | **String**| The ID of the staffing group to fetch | |


### Return type

[**StaffingGroupResponse**](StaffingGroupResponse)


## getWorkforcemanagementBusinessunitStaffinggroups



> [StaffingGroupListing](StaffingGroupListing) getWorkforcemanagementBusinessunitStaffinggroups(businessUnitId, managementUnitId, forceDownloadService)

Gets a list of staffing groups



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/staffinggroups  

Requires ANY permissions: 

* wfm:staffingGroup:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let managementUnitId: String = "" // The ID of the management unit to get management unit specific staffing groups
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitStaffinggroups(businessUnitId: businessUnitId, managementUnitId: managementUnitId, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitStaffinggroups was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **managementUnitId** | **String**| The ID of the management unit to get management unit specific staffing groups | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**StaffingGroupListing**](StaffingGroupListing)


## getWorkforcemanagementBusinessunitTimeofflimit



> [BuTimeOffLimitResponse](BuTimeOffLimitResponse) getWorkforcemanagementBusinessunitTimeofflimit(businessUnitId, timeOffLimitId)

Gets a time-off limit object

Returns properties of time-off limit object, but not daily values



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}  

Requires ANY permissions: 

* wfm:timeOffLimit:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffLimitId: String = "" // The ID of the time-off limit to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeofflimit(businessUnitId: businessUnitId, timeOffLimitId: timeOffLimitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeofflimit was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffLimitId** | **String**| The ID of the time-off limit to fetch | |


### Return type

[**BuTimeOffLimitResponse**](BuTimeOffLimitResponse)


## getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJob



> [BuConvertTimeOffLimitGranularityJobResponse](BuConvertTimeOffLimitGranularityJobResponse) getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJob(businessUnitId, timeOffLimitId, jobId)

Query the convert time-off limit granularity job operation. Only the user who started the operation can query the status.



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/granularityconversion/jobs/{jobId}  

Requires ANY permissions: 

* wfm:timeOffLimit:convertGranularity

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffLimitId: String = "" // The ID of the time-off limit
let jobId: String = "" // The ID of the convert time off limit granularity job

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJob(businessUnitId: businessUnitId, timeOffLimitId: timeOffLimitId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffLimitId** | **String**| The ID of the time-off limit | |
| **jobId** | **String**| The ID of the convert time off limit granularity job | |


### Return type

[**BuConvertTimeOffLimitGranularityJobResponse**](BuConvertTimeOffLimitGranularityJobResponse)


## getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJobs



> [BuConvertTimeOffGranularityLimitJobListing](BuConvertTimeOffGranularityLimitJobListing) getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJobs(businessUnitId, timeOffLimitId, statuses)

Query the list of convert time-off limit granularity job operation.



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/granularityconversion/jobs  

Requires ANY permissions: 

* wfm:timeOffLimit:convertGranularity

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffLimitId: String = "" // The ID of the time-off limit
let statuses: WorkforceManagementAPI.Statuses_getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJobs = WorkforceManagementAPI.Statuses_getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJobs.enummember // Status to filter the list of jobs

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJobs(businessUnitId: businessUnitId, timeOffLimitId: timeOffLimitId, statuses: statuses) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeofflimitGranularityconversionJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffLimitId** | **String**| The ID of the time-off limit | |
| **statuses** | **String**| Status to filter the list of jobs | [optional]<br />**Values**: complete ("Complete"), error ("Error"), processing ("Processing") |


### Return type

[**BuConvertTimeOffGranularityLimitJobListing**](BuConvertTimeOffGranularityLimitJobListing)


## getWorkforcemanagementBusinessunitTimeofflimits



> [BuTimeOffLimitListing](BuTimeOffLimitListing) getWorkforcemanagementBusinessunitTimeofflimits(businessUnitId, managementUnitId)

Gets a list of time-off limit objects



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits  

Requires ANY permissions: 

* wfm:timeOffLimit:view
* wfm:timeOffPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let managementUnitId: String = "" // The ID of the management unit to get management unit specific time-off limit objects

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeofflimits(businessUnitId: businessUnitId, managementUnitId: managementUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeofflimits was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **managementUnitId** | **String**| The ID of the management unit to get management unit specific time-off limit objects | [optional] |


### Return type

[**BuTimeOffLimitListing**](BuTimeOffLimitListing)


## getWorkforcemanagementBusinessunitTimeoffplan



> [BuTimeOffPlanResponse](BuTimeOffPlanResponse) getWorkforcemanagementBusinessunitTimeoffplan(businessUnitId, timeOffPlanId)

Gets a time-off plan



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans/{timeOffPlanId}  

Requires ANY permissions: 

* wfm:timeOffPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffPlanId: String = "" // The ID of the time-off plan to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeoffplan(businessUnitId: businessUnitId, timeOffPlanId: timeOffPlanId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeoffplan was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffPlanId** | **String**| The ID of the time-off plan to fetch | |


### Return type

[**BuTimeOffPlanResponse**](BuTimeOffPlanResponse)


## getWorkforcemanagementBusinessunitTimeoffplans



> [BuTimeOffPlanListing](BuTimeOffPlanListing) getWorkforcemanagementBusinessunitTimeoffplans(businessUnitId, managementUnitId, forceDownloadService, expand)

Gets a list of time-off plans



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans  

Requires ANY permissions: 

* wfm:timeOffPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let managementUnitId: String = "" // The ID of the management unit to get management unit specific staffing groups
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes
let expand: [String] = [""] // Include to access additional data for the time-off plans

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeoffplans(businessUnitId: businessUnitId, managementUnitId: managementUnitId, forceDownloadService: forceDownloadService, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitTimeoffplans was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **managementUnitId** | **String**| The ID of the management unit to get management unit specific staffing groups | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |
| **expand** | [**[String]**](String)| Include to access additional data for the time-off plans | [optional]<br />**Values**: overridedates ("overrideDates") |


### Return type

[**BuTimeOffPlanListing**](BuTimeOffPlanListing)


## getWorkforcemanagementBusinessunitUsers



> [BuUserListing](BuUserListing) getWorkforcemanagementBusinessunitUsers(businessUnitId, managementUnitIds)

Get users in the business unit



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/users  

Requires ANY permissions: 

* wfm:agent:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let managementUnitIds: [String] = [""] // The IDs of the management units for which to retrieve users

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitUsers(businessUnitId: businessUnitId, managementUnitIds: managementUnitIds) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitUsers was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **managementUnitIds** | [**[String]**](String)| The IDs of the management units for which to retrieve users | [optional] |


### Return type

[**BuUserListing**](BuUserListing)


## getWorkforcemanagementBusinessunitWeekSchedule



> [BuScheduleMetadata](BuScheduleMetadata) getWorkforcemanagementBusinessunitWeekSchedule(businessUnitId, weekId, scheduleId, expand)

Get the metadata for the schedule, describing which management units and agents are in the scheduleSchedule data can then be loaded with the query route



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}  

Requires ANY permissions: 

* wfm:schedule:view
* wfm:publishedSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let scheduleId: String = "" // The ID of the schedule
let expand: WorkforceManagementAPI.Expand_getWorkforcemanagementBusinessunitWeekSchedule = WorkforceManagementAPI.Expand_getWorkforcemanagementBusinessunitWeekSchedule.enummember // expand

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekSchedule(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekSchedule was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **scheduleId** | **String**| The ID of the schedule | |
| **expand** | **String**| expand | [optional]<br />**Values**: managementunitsAgents ("managementUnits.agents") |


### Return type

[**BuScheduleMetadata**](BuScheduleMetadata)


## getWorkforcemanagementBusinessunitWeekScheduleGenerationresults



> [ScheduleGenerationResult](ScheduleGenerationResult) getWorkforcemanagementBusinessunitWeekScheduleGenerationresults(businessUnitId, weekId, scheduleId)

Get the generation results for a generated schedule



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/generationresults  

Requires ANY permissions: 

* wfm:schedule:view
* wfm:publishedSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let scheduleId: String = "" // The ID of the schedule

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekScheduleGenerationresults(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekScheduleGenerationresults was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **scheduleId** | **String**| The ID of the schedule | |


### Return type

[**ScheduleGenerationResult**](ScheduleGenerationResult)


## getWorkforcemanagementBusinessunitWeekScheduleHeadcountforecast



> [BuHeadcountForecastResponse](BuHeadcountForecastResponse) getWorkforcemanagementBusinessunitWeekScheduleHeadcountforecast(businessUnitId, weekId, scheduleId, forceDownload)

Get the headcount forecast by planning group for the schedule



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/headcountforecast  

Requires ANY permissions: 

* wfm:schedule:view
* wfm:publishedSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let scheduleId: String = "" // The ID of the schedule
let forceDownload: Bool = true // Whether to force the result to come via download url.  For testing purposes only

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekScheduleHeadcountforecast(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId, forceDownload: forceDownload) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekScheduleHeadcountforecast was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **scheduleId** | **String**| The ID of the schedule | |
| **forceDownload** | **Bool**| Whether to force the result to come via download url.  For testing purposes only | [optional] |


### Return type

[**BuHeadcountForecastResponse**](BuHeadcountForecastResponse)


## getWorkforcemanagementBusinessunitWeekScheduleHistoryAgent



> [BuAgentScheduleHistoryResponse](BuAgentScheduleHistoryResponse) getWorkforcemanagementBusinessunitWeekScheduleHistoryAgent(businessUnitId, weekId, scheduleId, agentId)

Loads agent&#39;s schedule history.



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/history/agents/{agentId}  

Requires ANY permissions: 

* wfm:schedule:view
* wfm:publishedSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let scheduleId: String = "" // The ID of the schedule
let agentId: String = "" // THe ID of the agent

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekScheduleHistoryAgent(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId, agentId: agentId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekScheduleHistoryAgent was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **scheduleId** | **String**| The ID of the schedule | |
| **agentId** | **String**| THe ID of the agent | |


### Return type

[**BuAgentScheduleHistoryResponse**](BuAgentScheduleHistoryResponse)


## getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictions



> [PerformancePredictionResponse](PerformancePredictionResponse) getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictions(businessUnitId, weekId, scheduleId)

Get the performance prediction for the associated schedule



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/performancepredictions  

Requires ANY permissions: 

* wfm:schedule:view
* wfm:publishedSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the performance prediction belongs
let weekId: String = "" // First day of schedule week in yyyy-MM-dd format
let scheduleId: String = "" // The ID of the schedule the performance prediction belongs to

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictions(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictions was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the performance prediction belongs | |
| **weekId** | **String**| First day of schedule week in yyyy-MM-dd format | |
| **scheduleId** | **String**| The ID of the schedule the performance prediction belongs to | |


### Return type

[**PerformancePredictionResponse**](PerformancePredictionResponse)


## getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculation



> [PerformancePredictionRecalculationResponse](PerformancePredictionRecalculationResponse) getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculation(businessUnitId, weekId, scheduleId, recalculationId)

Get recalculated performance prediction result



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/performancepredictions/recalculations/{recalculationId}  

Requires ANY permissions: 

* wfm:schedule:view
* wfm:publishedSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the performance prediction belongs
let weekId: String = "" // First day of schedule week in yyyy-MM-dd format
let scheduleId: String = "" // The ID of the schedule the recalculation belongs to
let recalculationId: String = "" // The ID of the recalculation request

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculation(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId, recalculationId: recalculationId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the performance prediction belongs | |
| **weekId** | **String**| First day of schedule week in yyyy-MM-dd format | |
| **scheduleId** | **String**| The ID of the schedule the recalculation belongs to | |
| **recalculationId** | **String**| The ID of the recalculation request | |


### Return type

[**PerformancePredictionRecalculationResponse**](PerformancePredictionRecalculationResponse)


## getWorkforcemanagementBusinessunitWeekSchedules



> [BuScheduleListing](BuScheduleListing) getWorkforcemanagementBusinessunitWeekSchedules(businessUnitId, weekId, earliestWeekDate, latestWeekDate, includeOnlyPublished, expand)

Get the list of week schedules for the specified week

Use \&quot;recent\&quot; (without quotes) for the &#x60;weekId&#x60; path parameter to fetch all schedules for up to +/- 26 weeks from the current date. Response will include any schedule which spans the specified week



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules  

Requires ANY permissions: 

* wfm:schedule:view
* wfm:publishedSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: String = "" // First day of schedule week in yyyy-MM-dd format, or 'recent' (without quotes) to get recent schedules
let earliestWeekDate: Date = new Date(...) // If weekId == 'recent', specify the earliest schedule start week date (inclusive) to include in the 'recent' range, in yyyy-MM-dd format. Ignored if weekId != 'recent'. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let latestWeekDate: Date = new Date(...) // If weekId == 'recent', specify the latest schedule start week date (inclusive) to include in the 'recent' range, in yyyy-MM-dd format. Ignored if weekId != 'recent'. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let includeOnlyPublished: Bool = true // includeOnlyPublished
let expand: WorkforceManagementAPI.Expand_getWorkforcemanagementBusinessunitWeekSchedules = WorkforceManagementAPI.Expand_getWorkforcemanagementBusinessunitWeekSchedules.enummember // expand

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekSchedules(businessUnitId: businessUnitId, weekId: weekId, earliestWeekDate: earliestWeekDate, latestWeekDate: latestWeekDate, includeOnlyPublished: includeOnlyPublished, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekSchedules was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **String**| First day of schedule week in yyyy-MM-dd format, or 'recent' (without quotes) to get recent schedules | |
| **earliestWeekDate** | **Date**| If weekId == 'recent', specify the earliest schedule start week date (inclusive) to include in the 'recent' range, in yyyy-MM-dd format. Ignored if weekId != 'recent'. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | [optional] |
| **latestWeekDate** | **Date**| If weekId == 'recent', specify the latest schedule start week date (inclusive) to include in the 'recent' range, in yyyy-MM-dd format. Ignored if weekId != 'recent'. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | [optional] |
| **includeOnlyPublished** | **Bool**| includeOnlyPublished | [optional] |
| **expand** | **String**| expand | [optional]<br />**Values**: shorttermforecastDescription ("shortTermForecast.description") |


### Return type

[**BuScheduleListing**](BuScheduleListing)


## getWorkforcemanagementBusinessunitWeekShorttermforecast



> [BuShortTermForecast](BuShortTermForecast) getWorkforcemanagementBusinessunitWeekShorttermforecast(businessUnitId, weekDateId, forecastId, expand)

Get a short term forecast



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts/{forecastId}  

Requires ANY permissions: 

* wfm:shortTermForecast:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: Date = new Date(...) // The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let forecastId: String = "" // The ID of the forecast
let expand: [String] = [""] // Include to access additional data on the forecast

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecast(businessUnitId: businessUnitId, weekDateId: weekDateId, forecastId: forecastId, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecast was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **Date**| The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **forecastId** | **String**| The ID of the forecast | |
| **expand** | [**[String]**](String)| Include to access additional data on the forecast | [optional]<br />**Values**: planninggroups ("planningGroups"), generationresults ("generationResults") |


### Return type

[**BuShortTermForecast**](BuShortTermForecast)


## getWorkforcemanagementBusinessunitWeekShorttermforecastData



> [BuForecastResultResponse](BuForecastResultResponse) getWorkforcemanagementBusinessunitWeekShorttermforecastData(businessUnitId, weekDateId, forecastId, weekNumber, forceDownloadService)

Get the result of a short term forecast calculation

Includes modifications unless you pass the doNotApplyModifications query parameter



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts/{forecastId}/data  

Requires ANY permissions: 

* wfm:shortTermForecast:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: Date = new Date(...) // The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let forecastId: String = "" // The ID of the forecast
let weekNumber: Int = 0 // The week number to fetch (for multi-week forecasts)
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service.  For testing/app development purposes

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecastData(businessUnitId: businessUnitId, weekDateId: weekDateId, forecastId: forecastId, weekNumber: weekNumber, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecastData was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **Date**| The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **forecastId** | **String**| The ID of the forecast | |
| **weekNumber** | **Int**| The week number to fetch (for multi-week forecasts) | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service.  For testing/app development purposes | [optional] |


### Return type

[**BuForecastResultResponse**](BuForecastResultResponse)


## getWorkforcemanagementBusinessunitWeekShorttermforecastGenerationresults



> [BuForecastGenerationResult](BuForecastGenerationResult) getWorkforcemanagementBusinessunitWeekShorttermforecastGenerationresults(businessUnitId, weekDateId, forecastId)

Gets the forecast generation results



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts/{forecastId}/generationresults  

Requires ANY permissions: 

* wfm:shortTermForecast:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: Date = new Date(...) // The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let forecastId: String = "" // The ID of the forecast

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecastGenerationresults(businessUnitId: businessUnitId, weekDateId: weekDateId, forecastId: forecastId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecastGenerationresults was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **Date**| The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **forecastId** | **String**| The ID of the forecast | |


### Return type

[**BuForecastGenerationResult**](BuForecastGenerationResult)


## getWorkforcemanagementBusinessunitWeekShorttermforecastLongtermforecastdata



> [LongTermForecastResultResponse](LongTermForecastResultResponse) getWorkforcemanagementBusinessunitWeekShorttermforecastLongtermforecastdata(businessUnitId, weekDateId, forecastId, forceDownloadService)

Get the result of a long term forecast calculation

Includes modifications unless you pass the doNotApplyModifications query parameter



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts/{forecastId}/longtermforecastdata  

Requires ANY permissions: 

* wfm:shortTermForecast:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: Date = new Date(...) // The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let forecastId: String = "" // The ID of the forecast
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service.  For testing/app development purposes

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecastLongtermforecastdata(businessUnitId: businessUnitId, weekDateId: weekDateId, forecastId: forecastId, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecastLongtermforecastdata was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **Date**| The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **forecastId** | **String**| The ID of the forecast | |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service.  For testing/app development purposes | [optional] |


### Return type

[**LongTermForecastResultResponse**](LongTermForecastResultResponse)


## getWorkforcemanagementBusinessunitWeekShorttermforecastPlanninggroups



> [ForecastPlanningGroupsResponse](ForecastPlanningGroupsResponse) getWorkforcemanagementBusinessunitWeekShorttermforecastPlanninggroups(businessUnitId, weekDateId, forecastId)

Gets the forecast planning group snapshot



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts/{forecastId}/planninggroups  

Requires ANY permissions: 

* wfm:shortTermForecast:view
* wfm:schedule:view
* wfm:publishedSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: Date = new Date(...) // The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let forecastId: String = "" // The ID of the forecast

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecastPlanninggroups(businessUnitId: businessUnitId, weekDateId: weekDateId, forecastId: forecastId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecastPlanninggroups was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **Date**| The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **forecastId** | **String**| The ID of the forecast | |


### Return type

[**ForecastPlanningGroupsResponse**](ForecastPlanningGroupsResponse)


## getWorkforcemanagementBusinessunitWeekShorttermforecastStaffingrequirement



> [BuForecastStaffingRequirementsResultResponse](BuForecastStaffingRequirementsResultResponse) getWorkforcemanagementBusinessunitWeekShorttermforecastStaffingrequirement(businessUnitId, weekDateId, forecastId, weekNumbers, expand)

Get the staffing requirement by planning group for a forecast



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts/{forecastId}/staffingrequirement  

Requires ANY permissions: 

* wfm:staffingRequirement:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: Date = new Date(...) // The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let forecastId: String = "" // The ID of the forecast
let weekNumbers: [String] = [""] // The week numbers to fetch (for multi-week forecasts) staffing requirements. Returns all week data if the list is not specified
let expand: [String] = [""] // Expand to include minimum staffing values in (staffing requirement response or applied to base staffing requirement values)

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecastStaffingrequirement(businessUnitId: businessUnitId, weekDateId: weekDateId, forecastId: forecastId, weekNumbers: weekNumbers, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecastStaffingrequirement was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **Date**| The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **forecastId** | **String**| The ID of the forecast | |
| **weekNumbers** | [**[String]**](String)| The week numbers to fetch (for multi-week forecasts) staffing requirements. Returns all week data if the list is not specified | [optional] |
| **expand** | [**[String]**](String)| Expand to include minimum staffing values in (staffing requirement response or applied to base staffing requirement values) | [optional]<br />**Values**: resultsPlanninggroupstaffingrequirementsMinimumstaffperinterval ("results.planningGroupStaffingRequirements.minimumStaffPerInterval"), resultsPlanninggroupstaffingrequirementsEffectivestaffperinterval ("results.planningGroupStaffingRequirements.effectiveStaffPerInterval") |


### Return type

[**BuForecastStaffingRequirementsResultResponse**](BuForecastStaffingRequirementsResultResponse)


## getWorkforcemanagementBusinessunitWeekShorttermforecasts



> [BuShortTermForecastListing](BuShortTermForecastListing) getWorkforcemanagementBusinessunitWeekShorttermforecasts(businessUnitId, weekDateId)

Get short term forecasts

Use \&quot;recent\&quot; (without quotes) for the &#x60;weekDateId&#x60; path parameter to fetch all forecasts for up to +/- 26 weeks from the current date. Response will include any forecast which spans the specified week



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts  

Requires ANY permissions: 

* wfm:schedule:generate
* wfm:shortTermForecast:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: String = "" // The week start date of the forecast in yyyy-MM-dd format or 'recent' (without quotes) to fetch recent forecasts

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecasts(businessUnitId: businessUnitId, weekDateId: weekDateId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWeekShorttermforecasts was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **String**| The week start date of the forecast in yyyy-MM-dd format or 'recent' (without quotes) to fetch recent forecasts | |


### Return type

[**BuShortTermForecastListing**](BuShortTermForecastListing)


## getWorkforcemanagementBusinessunitWorkplanbid



> [WorkPlanBid](WorkPlanBid) getWorkforcemanagementBusinessunitWorkplanbid(businessUnitId, bidId)

Get a work plan bid



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids/{bidId}  

Requires ANY permissions: 

* wfm:workPlanBid:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The id of the workplanbid

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWorkplanbid(businessUnitId: businessUnitId, bidId: bidId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWorkplanbid was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The id of the workplanbid | |


### Return type

[**WorkPlanBid**](WorkPlanBid)


## getWorkforcemanagementBusinessunitWorkplanbidGroup



> [WorkPlanBidGroupResponse](WorkPlanBidGroupResponse) getWorkforcemanagementBusinessunitWorkplanbidGroup(businessUnitId, bidId, bidGroupId)

Get a bid group by bid group Id



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids/{bidId}/groups/{bidGroupId}  

Requires ANY permissions: 

* wfm:workPlanBidGroup:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The work plan bid id of the bid groups
let bidGroupId: String = "" // Work Plan Bid Group id

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWorkplanbidGroup(businessUnitId: businessUnitId, bidId: bidId, bidGroupId: bidGroupId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWorkplanbidGroup was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The work plan bid id of the bid groups | |
| **bidGroupId** | **String**| Work Plan Bid Group id | |


### Return type

[**WorkPlanBidGroupResponse**](WorkPlanBidGroupResponse)


## getWorkforcemanagementBusinessunitWorkplanbidGroupPreferences



> [AdminAgentWorkPlanPreferenceResponse](AdminAgentWorkPlanPreferenceResponse) getWorkforcemanagementBusinessunitWorkplanbidGroupPreferences(businessUnitId, bidId, bidGroupId)

Gets the work plan preferences of all the agents in the work plan bid group



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids/{bidId}/groups/{bidGroupId}/preferences  

Requires ANY permissions: 

* wfm:workPlanBidGroup:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The work plan bid id of the bid groups
let bidGroupId: String = "" // The ID of the work plan bid group

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWorkplanbidGroupPreferences(businessUnitId: businessUnitId, bidId: bidId, bidGroupId: bidGroupId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWorkplanbidGroupPreferences was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The work plan bid id of the bid groups | |
| **bidGroupId** | **String**| The ID of the work plan bid group | |


### Return type

[**AdminAgentWorkPlanPreferenceResponse**](AdminAgentWorkPlanPreferenceResponse)


## getWorkforcemanagementBusinessunitWorkplanbidGroupsSummary



> [WorkPlanBidGroupSummaryList](WorkPlanBidGroupSummaryList) getWorkforcemanagementBusinessunitWorkplanbidGroupsSummary(businessUnitId, bidId)

Get summary of bid groups that belong to a work plan bid



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids/{bidId}/groups/summary  

Requires ANY permissions: 

* wfm:workPlanBidGroup:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The work plan bid id of the bid groups

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWorkplanbidGroupsSummary(businessUnitId: businessUnitId, bidId: bidId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWorkplanbidGroupsSummary was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The work plan bid id of the bid groups | |


### Return type

[**WorkPlanBidGroupSummaryList**](WorkPlanBidGroupSummaryList)


## getWorkforcemanagementBusinessunitWorkplanbids



> [WorkPlanBidListResponse](WorkPlanBidListResponse) getWorkforcemanagementBusinessunitWorkplanbids(businessUnitId)

Get list of work plan bids



Wraps GET /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids  

Requires ANY permissions: 

* wfm:workPlanBid:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitWorkplanbids(businessUnitId: businessUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitWorkplanbids was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |


### Return type

[**WorkPlanBidListResponse**](WorkPlanBidListResponse)


## getWorkforcemanagementBusinessunits



> [BusinessUnitListing](BusinessUnitListing) getWorkforcemanagementBusinessunits(feature, divisionId)

Get business units



Wraps GET /api/v2/workforcemanagement/businessunits  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let feature: WorkforceManagementAPI.Feature_getWorkforcemanagementBusinessunits = WorkforceManagementAPI.Feature_getWorkforcemanagementBusinessunits.enummember // If specified, the list of business units for which the user is authorized to use the requested feature will be returned
let divisionId: String = "" // If specified, the list of business units belonging to the specified division will be returned

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunits(feature: feature, divisionId: divisionId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunits was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **feature** | **String**| If specified, the list of business units for which the user is authorized to use the requested feature will be returned | [optional]<br />**Values**: agentHistoricalAdherence ("AgentHistoricalAdherence"), agentHistoricalAdherenceConformance ("AgentHistoricalAdherenceConformance"), agentSchedule ("AgentSchedule"), agentAdherenceAdjustments ("AgentAdherenceAdjustments"), agentTimeOffRequest ("AgentTimeOffRequest"), agentWorkPlanBid ("AgentWorkPlanBid"), agentScheduleBid ("AgentScheduleBid"), agentScheduleChangeConstraint ("AgentScheduleChangeConstraint"), agentShiftActivityRule ("AgentShiftActivityRule"), agentShiftTrade ("AgentShiftTrade"), alternativeShift ("AlternativeShift"), coaching ("Coaching"), learning ("Learning"), agentUnavailableTimes ("AgentUnavailableTimes"), agentSelfScheduleJob ("AgentSelfScheduleJob"), agentSelfScheduleOffers ("AgentSelfScheduleOffers"), agentSelfScheduleQuery ("AgentSelfScheduleQuery"), agentSelfScheduleActivityMove ("AgentSelfScheduleActivityMove"), selfScheduleSettings ("SelfScheduleSettings"), agentSelfScheduleSettings ("AgentSelfScheduleSettings"), agentOpportunitiesQuery ("AgentOpportunitiesQuery"), agentOpportunitiesEnrollments ("AgentOpportunitiesEnrollments"), agentOpportunitiesEnrollmentsStatuses ("AgentOpportunitiesEnrollmentsStatuses"), agentOpportunitySettings ("AgentOpportunitySettings"), agentSchedulingPreferencesQuery ("AgentSchedulingPreferencesQuery"), agentSchedulingPreferences ("AgentSchedulingPreferences"), agentSchedulingPreferencesSettings ("AgentSchedulingPreferencesSettings"), activityCodes ("ActivityCodes"), activityPlans ("ActivityPlans"), activityPlanDeletionJob ("ActivityPlanDeletionJob"), activityPlanOccurrenceDeletionJob ("ActivityPlanOccurrenceDeletionJob"), activityPlanOccurrenceRunJob ("ActivityPlanOccurrenceRunJob"), activityPlanOccurrenceSessionDeletionJob ("ActivityPlanOccurrenceSessionDeletionJob"), activityPlanOccurrenceSessionUsersDeletionJob ("ActivityPlanOccurrenceSessionUsersDeletionJob"), activityPlanSessionCreateJob ("ActivityPlanSessionCreateJob"), activityPlanSessionEditJob ("ActivityPlanSessionEditJob"), activityPlanSummary ("ActivityPlanSummary"), activityPlanRuleQuery ("ActivityPlanRuleQuery"), activityPlanRunJob ("ActivityPlanRunJob"), adherenceAdjustmentsSettings ("AdherenceAdjustmentsSettings"), adherenceAdjustmentsReasonCodes ("AdherenceAdjustmentsReasonCodes"), adherenceAdjustments ("AdherenceAdjustments"), unavailableTimes ("UnavailableTimes"), agents ("Agents"), buActivityCodes ("BuActivityCodes"), businessUnits ("BusinessUnits"), capacityPlan ("CapacityPlan"), capacityPlanForecast ("CapacityPlanForecast"), capacityPlanForecastInputs ("CapacityPlanForecastInputs"), capacityPlanPerformancePrediction ("CapacityPlanPerformancePrediction"), continuousForecast ("ContinuousForecast"), mainForecastDiagnostics ("MainForecastDiagnostics"), predictionsForecastingScenarioJobs ("PredictionsForecastingScenarioJobs"), predictionsForecastingScenarios ("PredictionsForecastingScenarios"), historicalAdherence ("HistoricalAdherence"), historicalShrinkage ("HistoricalShrinkage"), intradayMonitoring ("IntradayMonitoring"), buIntradayMonitoring ("BuIntradayMonitoring"), managementUnits ("ManagementUnits"), realTimeAdherence ("RealTimeAdherence"), schedules ("Schedules"), buSchedules ("BuSchedules"), serviceGoalTemplates ("ServiceGoalTemplates"), planningGroups ("PlanningGroups"), planningGroupsRoutePathsActuals ("PlanningGroupsRoutePathsActuals"), longTermStaffing ("LongTermStaffing"), shiftTrading ("ShiftTrading"), shortTermForecasts ("ShortTermForecasts"), buShortTermForecasts ("BuShortTermForecasts"), staffingGroups ("StaffingGroups"), timeOffPlans ("TimeOffPlans"), timeOffRequests ("TimeOffRequests"), timeOffLimits ("TimeOffLimits"), workPlanBids ("WorkPlanBids"), workPlanBidGroups ("WorkPlanBidGroups"), workPlanRotations ("WorkPlanRotations"), workPlans ("WorkPlans"), scheduleBid ("ScheduleBid"), scheduleBidGroup ("ScheduleBidGroup"), scheduleChangeConstraint ("ScheduleChangeConstraint"), scheduleChangeConstraintBulk ("ScheduleChangeConstraintBulk"), scheduleChangeConstraintListing ("ScheduleChangeConstraintListing"), scheduleChangeConstraintWorkPlans ("ScheduleChangeConstraintWorkPlans"), shiftActivityRule ("ShiftActivityRule"), shiftActivityRuleBulk ("ShiftActivityRuleBulk"), shiftActivityRuleListing ("ShiftActivityRuleListing"), shiftActivityRuleWorkPlans ("ShiftActivityRuleWorkPlans"), opportunities ("Opportunities"), opportunitySettings ("OpportunitySettings"), opportunitiesQuery ("OpportunitiesQuery"), opportunitiesEnrollmentsQuery ("OpportunitiesEnrollmentsQuery"), opportunitiesExternalActivitiesQuery ("OpportunitiesExternalActivitiesQuery"), opportunitiesStatuses ("OpportunitiesStatuses"), opportunitiesEnrollmentsStatuses ("OpportunitiesEnrollmentsStatuses"), schedulingPreferencesQuery ("SchedulingPreferencesQuery"), schedulingPreferencesSettings ("SchedulingPreferencesSettings"), schedulingPreferencesSchedulesQuery ("SchedulingPreferencesSchedulesQuery"), schedulingPreferencesSettingsQuery ("SchedulingPreferencesSettingsQuery"), decisionMetrics ("DecisionMetrics") |
| **divisionId** | **String**| If specified, the list of business units belonging to the specified division will be returned | [optional] |


### Return type

[**BusinessUnitListing**](BusinessUnitListing)


## getWorkforcemanagementBusinessunitsDivisionviews



> [BusinessUnitListing](BusinessUnitListing) getWorkforcemanagementBusinessunitsDivisionviews(divisionId)

Get business units across divisions



Wraps GET /api/v2/workforcemanagement/businessunits/divisionviews  

Requires ANY permissions: 

* wfm:businessUnit:search

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let divisionId: [String] = [""] // The divisionIds to filter by. If omitted, will return business units in all divisions

// Code example
WorkforceManagementAPI.getWorkforcemanagementBusinessunitsDivisionviews(divisionId: divisionId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementBusinessunitsDivisionviews was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **divisionId** | [**[String]**](String)| The divisionIds to filter by. If omitted, will return business units in all divisions | [optional] |


### Return type

[**BusinessUnitListing**](BusinessUnitListing)


## getWorkforcemanagementCalendarDataIcs



> String getWorkforcemanagementCalendarDataIcs(calendarId)

Get ics formatted calendar based on shareable link



Wraps GET /api/v2/workforcemanagement/calendar/data/ics  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let calendarId: String = "" // The id of the ics-formatted calendar

// Code example
WorkforceManagementAPI.getWorkforcemanagementCalendarDataIcs(calendarId: calendarId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementCalendarDataIcs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **calendarId** | **String**| The id of the ics-formatted calendar | |


### Return type

**String**


## getWorkforcemanagementCalendarUrlIcs



> [CalendarUrlResponse](CalendarUrlResponse) getWorkforcemanagementCalendarUrlIcs()

Get existing calendar link for the current user



Wraps GET /api/v2/workforcemanagement/calendar/url/ics  

Requires ALL permissions: 

* wfm:agentSchedule:sync
* wfm:agentSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementCalendarUrlIcs() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementCalendarUrlIcs was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**CalendarUrlResponse**](CalendarUrlResponse)


## getWorkforcemanagementHistoricaldataBulkRemoveJob



> [HistoricalImportDeleteFilesJobResponse](HistoricalImportDeleteFilesJobResponse) getWorkforcemanagementHistoricaldataBulkRemoveJob(jobId)

Retrieves delete job status for historical data imports associated with the job id



Wraps GET /api/v2/workforcemanagement/historicaldata/bulk/remove/jobs/{jobId}  

Requires ALL permissions: 

* wfm:historicalData:upload

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The job ID of the historical data delete request

// Code example
WorkforceManagementAPI.getWorkforcemanagementHistoricaldataBulkRemoveJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementHistoricaldataBulkRemoveJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The job ID of the historical data delete request | |


### Return type

[**HistoricalImportDeleteFilesJobResponse**](HistoricalImportDeleteFilesJobResponse)


## getWorkforcemanagementHistoricaldataBulkRemoveJobs



> [HistoricalImportOverallDeleteStatusResponse](HistoricalImportOverallDeleteStatusResponse) getWorkforcemanagementHistoricaldataBulkRemoveJobs()

Retrieves all delete job status for historical data



Wraps GET /api/v2/workforcemanagement/historicaldata/bulk/remove/jobs  

Requires ALL permissions: 

* wfm:historicalData:upload

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementHistoricaldataBulkRemoveJobs() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementHistoricaldataBulkRemoveJobs was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**HistoricalImportOverallDeleteStatusResponse**](HistoricalImportOverallDeleteStatusResponse)


## getWorkforcemanagementHistoricaldataImportstatus



> [HistoricalImportStatusListing](HistoricalImportStatusListing) getWorkforcemanagementHistoricaldataImportstatus()

Retrieves status of the historical data imports of the organization



Wraps GET /api/v2/workforcemanagement/historicaldata/importstatus  

Requires ALL permissions: 

* wfm:historicalData:upload

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementHistoricaldataImportstatus() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementHistoricaldataImportstatus was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**HistoricalImportStatusListing**](HistoricalImportStatusListing)


## getWorkforcemanagementHistoricaldataImportstatusJobId



> [HistoricalImportStatusJobResponse](HistoricalImportStatusJobResponse) getWorkforcemanagementHistoricaldataImportstatusJobId(jobId)

Retrieves status of the historical data imports associated with job id



Wraps GET /api/v2/workforcemanagement/historicaldata/importstatus/{jobId}  

Requires ALL permissions: 

* wfm:historicalData:upload

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The job Id of the historical data import request

// Code example
WorkforceManagementAPI.getWorkforcemanagementHistoricaldataImportstatusJobId(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementHistoricaldataImportstatusJobId was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The job Id of the historical data import request | |


### Return type

[**HistoricalImportStatusJobResponse**](HistoricalImportStatusJobResponse)


## getWorkforcemanagementIntegrationsHris



> [WfmIntegrationListing](WfmIntegrationListing) getWorkforcemanagementIntegrationsHris()

Get integrations



Wraps GET /api/v2/workforcemanagement/integrations/hris  

Requires ANY permissions: 

* wfm:integration:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementIntegrationsHris() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementIntegrationsHris was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**WfmIntegrationListing**](WfmIntegrationListing)


## getWorkforcemanagementIntegrationsHrisTimeofftypesJob



> [HrisTimeOffTypesJobResponse](HrisTimeOffTypesJobResponse) getWorkforcemanagementIntegrationsHrisTimeofftypesJob(jobId)

Query the results of time off types job



Wraps GET /api/v2/workforcemanagement/integrations/hris/timeofftypes/jobs/{jobId}  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the job.

// Code example
WorkforceManagementAPI.getWorkforcemanagementIntegrationsHrisTimeofftypesJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementIntegrationsHrisTimeofftypesJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the job. | |


### Return type

[**HrisTimeOffTypesJobResponse**](HrisTimeOffTypesJobResponse)


## getWorkforcemanagementManagementunit



> [ManagementUnit](ManagementUnit) getWorkforcemanagementManagementunit(managementUnitId, expand)

Get management unit

settings.shortTermForecasting is deprecated and now lives on the business unit



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}  

Requires ANY permissions: 

* wfm:activityCode:add
* wfm:activityCode:delete
* wfm:activityCode:edit
* wfm:activityCode:view
* wfm:agent:edit
* wfm:agentSchedule:view
* wfm:agentTimeOffRequest:submit
* wfm:agent:view
* wfm:businessUnit:add
* wfm:businessUnit:delete
* wfm:businessUnit:edit
* wfm:businessUnit:view
* wfm:historicalAdherence:view
* wfm:shrinkage:view
* wfm:intraday:view
* wfm:managementUnit:add
* wfm:managementUnit:delete
* wfm:managementUnit:edit
* wfm:managementUnit:view
* wfm:publishedSchedule:view
* wfm:realtimeAdherence:view
* wfm:schedule:add
* wfm:schedule:delete
* wfm:schedule:edit
* wfm:schedule:generate
* wfm:schedule:view
* wfm:serviceGoalTemplate:add
* wfm:serviceGoalTemplate:delete
* wfm:serviceGoalTemplate:edit
* wfm:serviceGoalTemplate:view
* wfm:planningGroup:add
* wfm:planningGroup:delete
* wfm:planningGroup:edit
* wfm:planningGroup:view
* wfm:shiftTradeRequest:edit
* wfm:shiftTradeRequest:view
* wfm:agentShiftTradeRequest:participate
* wfm:shortTermForecast:add
* wfm:shortTermForecast:delete
* wfm:shortTermForecast:edit
* wfm:shortTermForecast:view
* wfm:staffingGroup:add
* wfm:staffingGroup:delete
* wfm:staffingGroup:edit
* wfm:staffingGroup:view
* wfm:timeOffLimit:add
* wfm:timeOffLimit:delete
* wfm:timeOffLimit:edit
* wfm:timeOffLimit:view
* wfm:timeOffPlan:add
* wfm:timeOffPlan:delete
* wfm:timeOffPlan:edit
* wfm:timeOffPlan:view
* wfm:timeOffRequest:add
* wfm:timeOffRequest:edit
* wfm:timeOffRequest:view
* wfm:workPlan:add
* wfm:workPlan:delete
* wfm:workPlan:edit
* wfm:workPlan:view
* wfm:workPlanRotation:add
* wfm:workPlanRotation:delete
* wfm:workPlanRotation:edit
* wfm:workPlanRotation:view
* wfm:agentSchedulingPreferencesQuery:view
* wfm:agentSchedulingPreferences:edit
* wfm:agentSchedulingPreferencesSettings:view
* wfm:schedulingPreferencesQuery:view
* wfm:schedulingPreferencesSettings:view
* wfm:schedulingPreferencesSettings:edit
* wfm:schedulingPreferencesSchedulesQuery:view
* wfm:schedulingPreferencesSettingsQuery:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let expand: [String] = [""] // 

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunit(managementUnitId: managementUnitId, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunit was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **expand** | [**[String]**](String)|  | [optional]<br />**Values**: settings ("settings"), settingsAdherence ("settings.adherence"), settingsTimeoff ("settings.timeOff"), settingsScheduling ("settings.scheduling"), settingsShorttermforecasting ("settings.shortTermForecasting"), settingsShifttrading ("settings.shiftTrading") |


### Return type

[**ManagementUnit**](ManagementUnit)


## getWorkforcemanagementManagementunitActivitycodes



> [ActivityCodeContainer](ActivityCodeContainer) getWorkforcemanagementManagementunitActivitycodes(managementUnitId)

Deprecated: Instead use /api/v2/workforcemanagement/businessunits/{businessUnitId}/activitycodes. Get the list of activity codes



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/activitycodes  

Requires ANY permissions: 

* wfm:activityCode:add
* wfm:activityCode:delete
* wfm:activityCode:edit
* wfm:activityCode:view
* wfm:agent:edit
* wfm:agentSchedule:view
* wfm:agentTimeOffRequest:submit
* wfm:agent:view
* wfm:businessUnit:add
* wfm:businessUnit:delete
* wfm:businessUnit:edit
* wfm:businessUnit:view
* wfm:historicalAdherence:view
* wfm:shrinkage:view
* wfm:intraday:view
* wfm:managementUnit:add
* wfm:managementUnit:delete
* wfm:managementUnit:edit
* wfm:managementUnit:view
* wfm:publishedSchedule:view
* wfm:realtimeAdherence:view
* wfm:schedule:add
* wfm:schedule:delete
* wfm:schedule:edit
* wfm:schedule:generate
* wfm:schedule:view
* wfm:shortTermForecast:add
* wfm:shortTermForecast:delete
* wfm:shortTermForecast:edit
* wfm:shortTermForecast:view
* wfm:timeOffRequest:add
* wfm:timeOffRequest:edit
* wfm:timeOffRequest:view
* wfm:workPlan:add
* wfm:workPlan:delete
* wfm:workPlan:edit
* wfm:workPlan:view
* wfm:workPlanRotation:add
* wfm:workPlanRotation:delete
* wfm:workPlanRotation:edit
* wfm:workPlanRotation:view
* wfm:agentSchedulingPreferencesQuery:view
* wfm:agentSchedulingPreferences:edit
* wfm:agentSchedulingPreferencesSettings:view
* wfm:schedulingPreferencesQuery:view
* wfm:schedulingPreferencesSettings:view
* wfm:schedulingPreferencesSettings:edit
* wfm:schedulingPreferencesSchedulesQuery:view
* wfm:schedulingPreferencesSettingsQuery:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitActivitycodes(managementUnitId: managementUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitActivitycodes was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |


### Return type

[**ActivityCodeContainer**](ActivityCodeContainer)


## getWorkforcemanagementManagementunitAdherence



> [UserScheduleAdherenceListing](UserScheduleAdherenceListing) getWorkforcemanagementManagementunitAdherence(managementUnitId, forceDownloadService)

Get a list of user schedule adherence records for the requested management unit



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/adherence  

Requires ANY permissions: 

* wfm:realtimeAdherence:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service.  For testing/app development purposes

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitAdherence(managementUnitId: managementUnitId, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitAdherence was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service.  For testing/app development purposes | [optional] |


### Return type

[**UserScheduleAdherenceListing**](UserScheduleAdherenceListing)


## getWorkforcemanagementManagementunitAgent



> [WfmAgent](WfmAgent) getWorkforcemanagementManagementunitAgent(managementUnitId, agentId, excludeCapabilities, expand)

Get data for agent in the management unit



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/agents/{agentId}  

Requires ANY permissions: 

* wfm:agent:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let agentId: String = "" // The agent id
let excludeCapabilities: Bool = true // Excludes all capabilities of the agent such as queues, languages, and skills
let expand: [String] = [""] // 

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitAgent(managementUnitId: managementUnitId, agentId: agentId, excludeCapabilities: excludeCapabilities, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitAgent was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **agentId** | **String**| The agent id | |
| **excludeCapabilities** | **Bool**| Excludes all capabilities of the agent such as queues, languages, and skills | [optional] |
| **expand** | [**[String]**](String)|  | [optional]<br />**Values**: workplanoverrides ("workPlanOverrides") |


### Return type

[**WfmAgent**](WfmAgent)


## getWorkforcemanagementManagementunitAgentShifttrades



> [ShiftTradeListResponse](ShiftTradeListResponse) getWorkforcemanagementManagementunitAgentShifttrades(managementUnitId, agentId)

Gets all the shift trades for a given agent

Deprecated. Use new route instead (/businessunits/{businessUnitId}/shifttrading/trades/query/jobs)



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/agents/{agentId}/shifttrades  

Requires ANY permissions: 

* wfm:shiftTradeRequest:edit
* wfm:shiftTradeRequest:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let agentId: String = "" // The agent id

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitAgentShifttrades(managementUnitId: managementUnitId, agentId: agentId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitAgentShifttrades was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **agentId** | **String**| The agent id | |


### Return type

[**ShiftTradeListResponse**](ShiftTradeListResponse)


## getWorkforcemanagementManagementunitDecisionmetrics



> [DecisionMetricsResponse](DecisionMetricsResponse) getWorkforcemanagementManagementunitDecisionmetrics(managementUnitId)

Gets the decision metrics of all user in given management unit



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/decisionmetrics  

Requires ANY permissions: 

* wfm:decisionMetrics:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitDecisionmetrics(managementUnitId: managementUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitDecisionmetrics was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |


### Return type

[**DecisionMetricsResponse**](DecisionMetricsResponse)


## getWorkforcemanagementManagementunitSelfscheduleSettings



> [SelfScheduleManagementUnitSettings](SelfScheduleManagementUnitSettings) getWorkforcemanagementManagementunitSelfscheduleSettings(managementUnitId)

Get admin self-scheduling settings for a management unit



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/selfschedule/settings  

Requires ANY permissions: 

* wfm:selfScheduleSettings:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitSelfscheduleSettings(managementUnitId: managementUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitSelfscheduleSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |


### Return type

[**SelfScheduleManagementUnitSettings**](SelfScheduleManagementUnitSettings)


## getWorkforcemanagementManagementunitShifttradesMatched



> [ShiftTradeMatchesSummaryResponse](ShiftTradeMatchesSummaryResponse) getWorkforcemanagementManagementunitShifttradesMatched(managementUnitId)

Gets a summary of all shift trades in the matched state

Deprecated. Use new route instead (/businessunits/{businessUnitId}/shifttrading/weeks/summary/jobs)



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/shifttrades/matched  

Requires ANY permissions: 

* wfm:shiftTradeRequest:view
* wfm:shiftTradeRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitShifttradesMatched(managementUnitId: managementUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitShifttradesMatched was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |


### Return type

[**ShiftTradeMatchesSummaryResponse**](ShiftTradeMatchesSummaryResponse)


## getWorkforcemanagementManagementunitShifttradesUsers



> [WfmUserEntityListing](WfmUserEntityListing) getWorkforcemanagementManagementunitShifttradesUsers(managementUnitId)

Gets list of users available for whom you can send direct shift trade requests



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/shifttrades/users  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitShifttradesUsers(managementUnitId: managementUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitShifttradesUsers was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |


### Return type

[**WfmUserEntityListing**](WfmUserEntityListing)


## getWorkforcemanagementManagementunitTimeofflimit



> [TimeOffLimit](TimeOffLimit) getWorkforcemanagementManagementunitTimeofflimit(managementUnitId, timeOffLimitId)

Gets a time off limit object

Returns properties of time off limit object, but not daily values. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId} instead



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeofflimits/{timeOffLimitId}  

Requires ANY permissions: 

* wfm:timeOffLimit:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let timeOffLimitId: String = "" // The ID of the time off limit to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitTimeofflimit(managementUnitId: managementUnitId, timeOffLimitId: timeOffLimitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitTimeofflimit was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **timeOffLimitId** | **String**| The ID of the time off limit to fetch | |


### Return type

[**TimeOffLimit**](TimeOffLimit)


## getWorkforcemanagementManagementunitTimeofflimits



> [TimeOffLimitListing](TimeOffLimitListing) getWorkforcemanagementManagementunitTimeofflimits(managementUnitId)

Gets a list of time off limit objects under management unit.

Currently only one time off limit object is allowed under management unit, so the list contains either 0 or 1 element. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits instead



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeofflimits  

Requires ANY permissions: 

* wfm:timeOffLimit:view
* wfm:timeOffPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitTimeofflimits(managementUnitId: managementUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitTimeofflimits was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |


### Return type

[**TimeOffLimitListing**](TimeOffLimitListing)


## getWorkforcemanagementManagementunitTimeoffplan



> [TimeOffPlan](TimeOffPlan) getWorkforcemanagementManagementunitTimeoffplan(managementUnitId, timeOffPlanId)

Gets a time off plan. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans/{timeOffPlanId} instead



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeoffplans/{timeOffPlanId}  

Requires ANY permissions: 

* wfm:timeOffPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit
let timeOffPlanId: String = "" // The ID of the time off plan to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitTimeoffplan(managementUnitId: managementUnitId, timeOffPlanId: timeOffPlanId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitTimeoffplan was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |
| **timeOffPlanId** | **String**| The ID of the time off plan to fetch | |


### Return type

[**TimeOffPlan**](TimeOffPlan)


## getWorkforcemanagementManagementunitTimeoffplans



> [TimeOffPlanListing](TimeOffPlanListing) getWorkforcemanagementManagementunitTimeoffplans(managementUnitId)

Gets a list of time off plans. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans instead



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeoffplans  

Requires ANY permissions: 

* wfm:timeOffPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitTimeoffplans(managementUnitId: managementUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitTimeoffplans was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |


### Return type

[**TimeOffPlanListing**](TimeOffPlanListing)


## getWorkforcemanagementManagementunitUserTimeoffrequest



> [TimeOffRequestResponse](TimeOffRequestResponse) getWorkforcemanagementManagementunitUserTimeoffrequest(managementUnitId, userId, timeOffRequestId)

Get a time off request



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/users/{userId}/timeoffrequests/{timeOffRequestId}  

Requires ANY permissions: 

* wfm:timeOffRequest:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let userId: String = "" // The userId to whom the Time Off Request applies.
let timeOffRequestId: String = "" // Time Off Request Id

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitUserTimeoffrequest(managementUnitId: managementUnitId, userId: userId, timeOffRequestId: timeOffRequestId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitUserTimeoffrequest was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **userId** | **String**| The userId to whom the Time Off Request applies. | |
| **timeOffRequestId** | **String**| Time Off Request Id | |


### Return type

[**TimeOffRequestResponse**](TimeOffRequestResponse)


## getWorkforcemanagementManagementunitUserTimeoffrequestTimeofflimits



> [QueryTimeOffLimitValuesResponse](QueryTimeOffLimitValuesResponse) getWorkforcemanagementManagementunitUserTimeoffrequestTimeofflimits(managementUnitId, userId, timeOffRequestId)

Retrieves time off limit, allocated and waitlisted values according to specific time off request



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/users/{userId}/timeoffrequests/{timeOffRequestId}/timeofflimits  

Requires ALL permissions: 

* wfm:timeOffRequest:view
* wfm:timeOffLimit:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let userId: String = "" // The userId to whom the time off request applies.
let timeOffRequestId: String = "" // The ID of the time off request, which dates and activityCodeId determine limit values to retrieve

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitUserTimeoffrequestTimeofflimits(managementUnitId: managementUnitId, userId: userId, timeOffRequestId: timeOffRequestId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitUserTimeoffrequestTimeofflimits was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **userId** | **String**| The userId to whom the time off request applies. | |
| **timeOffRequestId** | **String**| The ID of the time off request, which dates and activityCodeId determine limit values to retrieve | |


### Return type

[**QueryTimeOffLimitValuesResponse**](QueryTimeOffLimitValuesResponse)


## getWorkforcemanagementManagementunitUserTimeoffrequests



> [TimeOffRequestList](TimeOffRequestList) getWorkforcemanagementManagementunitUserTimeoffrequests(managementUnitId, userId)

Get a list of time off requests for a given user



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/users/{userId}/timeoffrequests  

Requires ANY permissions: 

* wfm:timeOffRequest:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let userId: String = "" // The userId to whom the Time Off Request applies.

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitUserTimeoffrequests(managementUnitId: managementUnitId, userId: userId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitUserTimeoffrequests was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **userId** | **String**| The userId to whom the Time Off Request applies. | |


### Return type

[**TimeOffRequestList**](TimeOffRequestList)


## getWorkforcemanagementManagementunitUsers



> [WfmUserEntityListing](WfmUserEntityListing) getWorkforcemanagementManagementunitUsers(managementUnitId)

Get users in the management unit



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/users  

Requires ANY permissions: 

* wfm:agent:view
* wfm:historicalAdherence:view
* wfm:publishedSchedule:view
* wfm:realtimeAdherence:view
* wfm:schedule:view
* wfm:staffingGroup:view
* wfm:timeOffRequest:view
* wfm:workPlanRotation:view
* wfm:workPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitUsers(managementUnitId: managementUnitId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitUsers was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |


### Return type

[**WfmUserEntityListing**](WfmUserEntityListing)


## getWorkforcemanagementManagementunitWeekSchedule



> [WeekScheduleResponse](WeekScheduleResponse) getWorkforcemanagementManagementunitWeekSchedule(managementUnitId, weekId, scheduleId, expand, forceDownloadService)

Deprecated.  Use the equivalent business unit resource instead. Get a week schedule



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/weeks/{weekId}/schedules/{scheduleId}  

Requires ANY permissions: 

* wfm:publishedSchedule:view
* wfm:schedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let weekId: String = "" // First day of schedule week in yyyy-MM-dd format.
let scheduleId: String = "" // The ID of the schedule to fetch
let expand: WorkforceManagementAPI.Expand_getWorkforcemanagementManagementunitWeekSchedule = WorkforceManagementAPI.Expand_getWorkforcemanagementManagementunitWeekSchedule.enummember // Which fields, if any, to expand
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service.  For testing/app development purposes

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitWeekSchedule(managementUnitId: managementUnitId, weekId: weekId, scheduleId: scheduleId, expand: expand, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitWeekSchedule was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **weekId** | **String**| First day of schedule week in yyyy-MM-dd format. | |
| **scheduleId** | **String**| The ID of the schedule to fetch | |
| **expand** | **String**| Which fields, if any, to expand | [optional]<br />**Values**: generationresults ("generationResults"), headcountforecast ("headcountForecast") |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service.  For testing/app development purposes | [optional] |


### Return type

[**WeekScheduleResponse**](WeekScheduleResponse)


## getWorkforcemanagementManagementunitWeekSchedules



> [WeekScheduleListResponse](WeekScheduleListResponse) getWorkforcemanagementManagementunitWeekSchedules(managementUnitId, weekId, includeOnlyPublished, earliestWeekDate, latestWeekDate)

Deprecated.  Use the equivalent business unit resource instead. Get the list of schedules in a week in management unit



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/weeks/{weekId}/schedules  

Requires ANY permissions: 

* wfm:publishedSchedule:view
* wfm:schedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let weekId: String = "" // First day of schedule week in yyyy-MM-dd format.
let includeOnlyPublished: Bool = true // Return only published schedules
let earliestWeekDate: String = "" // The start date of the earliest week to query in yyyy-MM-dd format
let latestWeekDate: String = "" // The start date of the latest week to query in yyyy-MM-dd format

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitWeekSchedules(managementUnitId: managementUnitId, weekId: weekId, includeOnlyPublished: includeOnlyPublished, earliestWeekDate: earliestWeekDate, latestWeekDate: latestWeekDate) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitWeekSchedules was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **weekId** | **String**| First day of schedule week in yyyy-MM-dd format. | |
| **includeOnlyPublished** | **Bool**| Return only published schedules | [optional] |
| **earliestWeekDate** | **String**| The start date of the earliest week to query in yyyy-MM-dd format | [optional] |
| **latestWeekDate** | **String**| The start date of the latest week to query in yyyy-MM-dd format | [optional] |


### Return type

[**WeekScheduleListResponse**](WeekScheduleListResponse)


## getWorkforcemanagementManagementunitWeekShifttrades



> [WeekShiftTradeListResponse](WeekShiftTradeListResponse) getWorkforcemanagementManagementunitWeekShifttrades(managementUnitId, weekDateId, evaluateMatches, includeCrossWeekShifts, forceDownloadService)

Gets all the shift trades for a given week

Deprecated. Use new route instead (/businessunits/{businessUnitId}/shifttrading/trades/evaluate/jobs)



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/weeks/{weekDateId}/shifttrades  

Requires ANY permissions: 

* wfm:shiftTradeRequest:view
* wfm:shiftTradeRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let weekDateId: Date = new Date(...) // The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let evaluateMatches: Bool = true // Whether to evaluate the matches for violations
let includeCrossWeekShifts: Bool = true // Whether to include all shift trades with either the initiating shift or the receiving shift in the week
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitWeekShifttrades(managementUnitId: managementUnitId, weekDateId: weekDateId, evaluateMatches: evaluateMatches, includeCrossWeekShifts: includeCrossWeekShifts, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitWeekShifttrades was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **weekDateId** | **Date**| The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **evaluateMatches** | **Bool**| Whether to evaluate the matches for violations | [optional] |
| **includeCrossWeekShifts** | **Bool**| Whether to include all shift trades with either the initiating shift or the receiving shift in the week | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**WeekShiftTradeListResponse**](WeekShiftTradeListResponse)


## getWorkforcemanagementManagementunitWorkplan



> [WorkPlan](WorkPlan) getWorkforcemanagementManagementunitWorkplan(managementUnitId, workPlanId, includeOnly)

Get a work plan



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplans/{workPlanId}  

Requires ANY permissions: 

* wfm:workPlanRotation:view
* wfm:workPlan:view
* wfm:schedule:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let workPlanId: String = "" // The ID of the work plan to fetch
let includeOnly: [String] = [""] // limit response to the specified fields

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitWorkplan(managementUnitId: managementUnitId, workPlanId: workPlanId, includeOnly: includeOnly) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitWorkplan was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **workPlanId** | **String**| The ID of the work plan to fetch | |
| **includeOnly** | [**[String]**](String)| limit response to the specified fields | [optional]<br />**Values**: agentcount ("agentCount"), agents ("agents"), optionaldays ("optionalDays"), shifts ("shifts"), shiftstartvariances ("shiftStartVariances") |


### Return type

[**WorkPlan**](WorkPlan)


## getWorkforcemanagementManagementunitWorkplanrotation



> [WorkPlanRotationResponse](WorkPlanRotationResponse) getWorkforcemanagementManagementunitWorkplanrotation(managementUnitId, workPlanRotationId)

Get a work plan rotation



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplanrotations/{workPlanRotationId}  

Requires ANY permissions: 

* wfm:workPlanRotation:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let workPlanRotationId: String = "" // The ID of the work plan rotation to fetch

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitWorkplanrotation(managementUnitId: managementUnitId, workPlanRotationId: workPlanRotationId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitWorkplanrotation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **workPlanRotationId** | **String**| The ID of the work plan rotation to fetch | |


### Return type

[**WorkPlanRotationResponse**](WorkPlanRotationResponse)


## getWorkforcemanagementManagementunitWorkplanrotations



> [WorkPlanRotationListResponse](WorkPlanRotationListResponse) getWorkforcemanagementManagementunitWorkplanrotations(managementUnitId, expand)

Get work plan rotations



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplanrotations  

Requires ANY permissions: 

* wfm:agent:view
* wfm:workPlanRotation:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let expand: [String] = [""] // 

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitWorkplanrotations(managementUnitId: managementUnitId, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitWorkplanrotations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **expand** | [**[String]**](String)|  | [optional]<br />**Values**: agents ("agents") |


### Return type

[**WorkPlanRotationListResponse**](WorkPlanRotationListResponse)


## getWorkforcemanagementManagementunitWorkplans



> [WorkPlanListResponse](WorkPlanListResponse) getWorkforcemanagementManagementunitWorkplans(managementUnitId, expand, exclude, forceDownloadService)

Get work plans

\&quot;expand&#x3D;details\&quot; is deprecated



Wraps GET /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplans  

Requires ANY permissions: 

* wfm:agent:view
* wfm:publishedSchedule:view
* wfm:schedule:view
* wfm:workPlanRotation:view
* wfm:workPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let expand: [String] = [""] // Include to access additional data on the work plans
let exclude: [String] = [""] // Exclude specific data on the work plans from the response
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitWorkplans(managementUnitId: managementUnitId, expand: expand, exclude: exclude, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitWorkplans was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **expand** | [**[String]**](String)| Include to access additional data on the work plans | [optional]<br />**Values**: agentcount ("agentCount"), agents ("agents"), optionaldays ("optionalDays"), shifts ("shifts"), shiftstartvariances ("shiftStartVariances"), details ("details") |
| **exclude** | [**[String]**](String)| Exclude specific data on the work plans from the response | [optional]<br />**Values**: shiftsActivities ("shifts.activities") |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**WorkPlanListResponse**](WorkPlanListResponse)


## getWorkforcemanagementManagementunits



> [ManagementUnitListing](ManagementUnitListing) getWorkforcemanagementManagementunits(pageSize, pageNumber, expand, feature, divisionId)

Get management units



Wraps GET /api/v2/workforcemanagement/managementunits  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let pageSize: Int = 0 // Deprecated, paging is not supported
let pageNumber: Int = 0 // Deprecated, paging is not supported
let expand: WorkforceManagementAPI.Expand_getWorkforcemanagementManagementunits = WorkforceManagementAPI.Expand_getWorkforcemanagementManagementunits.enummember // Deprecated, expand settings on the single MU route
let feature: WorkforceManagementAPI.Feature_getWorkforcemanagementManagementunits = WorkforceManagementAPI.Feature_getWorkforcemanagementManagementunits.enummember // If specified, the list of management units for which the user is authorized to use the requested feature will be returned
let divisionId: String = "" // If specified, the list of management units belonging to the specified division will be returned

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunits(pageSize: pageSize, pageNumber: pageNumber, expand: expand, feature: feature, divisionId: divisionId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunits was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **pageSize** | **Int**| Deprecated, paging is not supported | [optional] |
| **pageNumber** | **Int**| Deprecated, paging is not supported | [optional] |
| **expand** | **String**| Deprecated, expand settings on the single MU route | [optional]<br />**Values**: details ("details") |
| **feature** | **String**| If specified, the list of management units for which the user is authorized to use the requested feature will be returned | [optional]<br />**Values**: agentHistoricalAdherence ("AgentHistoricalAdherence"), agentHistoricalAdherenceConformance ("AgentHistoricalAdherenceConformance"), agentSchedule ("AgentSchedule"), agentAdherenceAdjustments ("AgentAdherenceAdjustments"), agentTimeOffRequest ("AgentTimeOffRequest"), agentWorkPlanBid ("AgentWorkPlanBid"), agentScheduleBid ("AgentScheduleBid"), agentScheduleChangeConstraint ("AgentScheduleChangeConstraint"), agentShiftActivityRule ("AgentShiftActivityRule"), agentShiftTrade ("AgentShiftTrade"), alternativeShift ("AlternativeShift"), coaching ("Coaching"), learning ("Learning"), agentUnavailableTimes ("AgentUnavailableTimes"), agentSelfScheduleJob ("AgentSelfScheduleJob"), agentSelfScheduleOffers ("AgentSelfScheduleOffers"), agentSelfScheduleQuery ("AgentSelfScheduleQuery"), agentSelfScheduleActivityMove ("AgentSelfScheduleActivityMove"), selfScheduleSettings ("SelfScheduleSettings"), agentSelfScheduleSettings ("AgentSelfScheduleSettings"), agentOpportunitiesQuery ("AgentOpportunitiesQuery"), agentOpportunitiesEnrollments ("AgentOpportunitiesEnrollments"), agentOpportunitiesEnrollmentsStatuses ("AgentOpportunitiesEnrollmentsStatuses"), agentOpportunitySettings ("AgentOpportunitySettings"), agentSchedulingPreferencesQuery ("AgentSchedulingPreferencesQuery"), agentSchedulingPreferences ("AgentSchedulingPreferences"), agentSchedulingPreferencesSettings ("AgentSchedulingPreferencesSettings"), activityCodes ("ActivityCodes"), activityPlans ("ActivityPlans"), activityPlanDeletionJob ("ActivityPlanDeletionJob"), activityPlanOccurrenceDeletionJob ("ActivityPlanOccurrenceDeletionJob"), activityPlanOccurrenceRunJob ("ActivityPlanOccurrenceRunJob"), activityPlanOccurrenceSessionDeletionJob ("ActivityPlanOccurrenceSessionDeletionJob"), activityPlanOccurrenceSessionUsersDeletionJob ("ActivityPlanOccurrenceSessionUsersDeletionJob"), activityPlanSessionCreateJob ("ActivityPlanSessionCreateJob"), activityPlanSessionEditJob ("ActivityPlanSessionEditJob"), activityPlanSummary ("ActivityPlanSummary"), activityPlanRuleQuery ("ActivityPlanRuleQuery"), activityPlanRunJob ("ActivityPlanRunJob"), adherenceAdjustmentsSettings ("AdherenceAdjustmentsSettings"), adherenceAdjustmentsReasonCodes ("AdherenceAdjustmentsReasonCodes"), adherenceAdjustments ("AdherenceAdjustments"), unavailableTimes ("UnavailableTimes"), agents ("Agents"), buActivityCodes ("BuActivityCodes"), businessUnits ("BusinessUnits"), capacityPlan ("CapacityPlan"), capacityPlanForecast ("CapacityPlanForecast"), capacityPlanForecastInputs ("CapacityPlanForecastInputs"), capacityPlanPerformancePrediction ("CapacityPlanPerformancePrediction"), continuousForecast ("ContinuousForecast"), mainForecastDiagnostics ("MainForecastDiagnostics"), predictionsForecastingScenarioJobs ("PredictionsForecastingScenarioJobs"), predictionsForecastingScenarios ("PredictionsForecastingScenarios"), historicalAdherence ("HistoricalAdherence"), historicalShrinkage ("HistoricalShrinkage"), intradayMonitoring ("IntradayMonitoring"), buIntradayMonitoring ("BuIntradayMonitoring"), managementUnits ("ManagementUnits"), realTimeAdherence ("RealTimeAdherence"), schedules ("Schedules"), buSchedules ("BuSchedules"), serviceGoalTemplates ("ServiceGoalTemplates"), planningGroups ("PlanningGroups"), planningGroupsRoutePathsActuals ("PlanningGroupsRoutePathsActuals"), longTermStaffing ("LongTermStaffing"), shiftTrading ("ShiftTrading"), shortTermForecasts ("ShortTermForecasts"), buShortTermForecasts ("BuShortTermForecasts"), staffingGroups ("StaffingGroups"), timeOffPlans ("TimeOffPlans"), timeOffRequests ("TimeOffRequests"), timeOffLimits ("TimeOffLimits"), workPlanBids ("WorkPlanBids"), workPlanBidGroups ("WorkPlanBidGroups"), workPlanRotations ("WorkPlanRotations"), workPlans ("WorkPlans"), scheduleBid ("ScheduleBid"), scheduleBidGroup ("ScheduleBidGroup"), scheduleChangeConstraint ("ScheduleChangeConstraint"), scheduleChangeConstraintBulk ("ScheduleChangeConstraintBulk"), scheduleChangeConstraintListing ("ScheduleChangeConstraintListing"), scheduleChangeConstraintWorkPlans ("ScheduleChangeConstraintWorkPlans"), shiftActivityRule ("ShiftActivityRule"), shiftActivityRuleBulk ("ShiftActivityRuleBulk"), shiftActivityRuleListing ("ShiftActivityRuleListing"), shiftActivityRuleWorkPlans ("ShiftActivityRuleWorkPlans"), opportunities ("Opportunities"), opportunitySettings ("OpportunitySettings"), opportunitiesQuery ("OpportunitiesQuery"), opportunitiesEnrollmentsQuery ("OpportunitiesEnrollmentsQuery"), opportunitiesExternalActivitiesQuery ("OpportunitiesExternalActivitiesQuery"), opportunitiesStatuses ("OpportunitiesStatuses"), opportunitiesEnrollmentsStatuses ("OpportunitiesEnrollmentsStatuses"), schedulingPreferencesQuery ("SchedulingPreferencesQuery"), schedulingPreferencesSettings ("SchedulingPreferencesSettings"), schedulingPreferencesSchedulesQuery ("SchedulingPreferencesSchedulesQuery"), schedulingPreferencesSettingsQuery ("SchedulingPreferencesSettingsQuery"), decisionMetrics ("DecisionMetrics") |
| **divisionId** | **String**| If specified, the list of management units belonging to the specified division will be returned | [optional] |


### Return type

[**ManagementUnitListing**](ManagementUnitListing)


## getWorkforcemanagementManagementunitsDivisionviews



> [ManagementUnitListing](ManagementUnitListing) getWorkforcemanagementManagementunitsDivisionviews(divisionId)

Get management units across divisions



Wraps GET /api/v2/workforcemanagement/managementunits/divisionviews  

Requires ANY permissions: 

* wfm:managementUnit:search

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let divisionId: [String] = [""] // The divisionIds to filter by. If omitted, will return all divisions

// Code example
WorkforceManagementAPI.getWorkforcemanagementManagementunitsDivisionviews(divisionId: divisionId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementManagementunitsDivisionviews was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **divisionId** | [**[String]**](String)| The divisionIds to filter by. If omitted, will return all divisions | [optional] |


### Return type

[**ManagementUnitListing**](ManagementUnitListing)


## getWorkforcemanagementNotifications



> [NotificationsResponse](NotificationsResponse) getWorkforcemanagementNotifications()

Get a list of notifications for the current user

Notifications are only initially sent if you have the relevant Notify and Edit permissions



Wraps GET /api/v2/workforcemanagement/notifications  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementNotifications() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementNotifications was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**NotificationsResponse**](NotificationsResponse)


## getWorkforcemanagementSchedulebidPreference



> [AgentScheduleBiddingPreferenceResponse](AgentScheduleBiddingPreferenceResponse) getWorkforcemanagementSchedulebidPreference(bidId)

Gets an agent&#39;s schedule bidding preference



Wraps GET /api/v2/workforcemanagement/schedulebids/{bidId}/preference  

Requires ANY permissions: 

* wfm:agentScheduleBid:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let bidId: String = "" // The ID of the schedule bid

// Code example
WorkforceManagementAPI.getWorkforcemanagementSchedulebidPreference(bidId: bidId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementSchedulebidPreference was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bidId** | **String**| The ID of the schedule bid | |


### Return type

[**AgentScheduleBiddingPreferenceResponse**](AgentScheduleBiddingPreferenceResponse)


## getWorkforcemanagementSchedulebidSchedulesets



> [AgentScheduleBidScheduleSetResponse](AgentScheduleBidScheduleSetResponse) getWorkforcemanagementSchedulebidSchedulesets(bidId)

Gets an agent&#39;s schedule sets for a bid



Wraps GET /api/v2/workforcemanagement/schedulebids/{bidId}/schedulesets  

Requires ANY permissions: 

* wfm:agentScheduleBid:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let bidId: String = "" // The ID of the schedule bid

// Code example
WorkforceManagementAPI.getWorkforcemanagementSchedulebidSchedulesets(bidId: bidId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementSchedulebidSchedulesets was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bidId** | **String**| The ID of the schedule bid | |


### Return type

[**AgentScheduleBidScheduleSetResponse**](AgentScheduleBidScheduleSetResponse)


## getWorkforcemanagementSchedulebids



> [AgentScheduleBids](AgentScheduleBids) getWorkforcemanagementSchedulebids()

Gets the list of schedule bids that belong to an agent. It will fetch an open bid or upcoming bid or a bid that is closed recently



Wraps GET /api/v2/workforcemanagement/schedulebids  

Requires ANY permissions: 

* wfm:agentScheduleBid:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementSchedulebids() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementSchedulebids was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**AgentScheduleBids**](AgentScheduleBids)


## getWorkforcemanagementSchedulingjob



> [SchedulingStatusResponse](SchedulingStatusResponse) getWorkforcemanagementSchedulingjob(jobId)

Get status of the scheduling job



Wraps GET /api/v2/workforcemanagement/schedulingjobs/{jobId}  

Requires ANY permissions: 

* wfm:schedulingrequest:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The id of the scheduling job

// Code example
WorkforceManagementAPI.getWorkforcemanagementSchedulingjob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementSchedulingjob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The id of the scheduling job | |


### Return type

[**SchedulingStatusResponse**](SchedulingStatusResponse)


## getWorkforcemanagementSelfscheduleActivitymove



> [SelfScheduleActivityMoveListItem](SelfScheduleActivityMoveListItem) getWorkforcemanagementSelfscheduleActivitymove(activityMoveId)

Lookup a single agent activity move based on its identifier



Wraps GET /api/v2/workforcemanagement/selfschedule/activitymoves/{activityMoveId}  

Requires ANY permissions: 

* wfm:agentSelfScheduleActivityMove:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let activityMoveId: String = "" // The ID of the activity move

// Code example
WorkforceManagementAPI.getWorkforcemanagementSelfscheduleActivitymove(activityMoveId: activityMoveId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementSelfscheduleActivitymove was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **activityMoveId** | **String**| The ID of the activity move | |


### Return type

[**SelfScheduleActivityMoveListItem**](SelfScheduleActivityMoveListItem)


## getWorkforcemanagementSelfscheduleJob



> [SelfScheduleJob](SelfScheduleJob) getWorkforcemanagementSelfscheduleJob(jobId)

View result of create self-schedule activity move operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/selfschedule/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentSelfScheduleJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementSelfscheduleJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementSelfscheduleJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the job | |


### Return type

[**SelfScheduleJob**](SelfScheduleJob)


## getWorkforcemanagementSelfscheduleOffersJob



> [SelfScheduleOffersJob](SelfScheduleOffersJob) getWorkforcemanagementSelfscheduleOffersJob(jobId)

View result of self-schedule search for best time for offer operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/selfschedule/offers/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentSelfScheduleOffers:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the offer job

// Code example
WorkforceManagementAPI.getWorkforcemanagementSelfscheduleOffersJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementSelfscheduleOffersJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the offer job | |


### Return type

[**SelfScheduleOffersJob**](SelfScheduleOffersJob)


## getWorkforcemanagementSelfscheduleQuery



> [SelfScheduleQuery](SelfScheduleQuery) getWorkforcemanagementSelfscheduleQuery()

Query self-schedule activity moves for agent



Wraps GET /api/v2/workforcemanagement/selfschedule/query  

Requires ANY permissions: 

* wfm:agentSelfScheduleQuery:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementSelfscheduleQuery() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementSelfscheduleQuery was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**SelfScheduleQuery**](SelfScheduleQuery)


## getWorkforcemanagementSelfscheduleSettings



> [SelfScheduleAgentManagementUnitSettings](SelfScheduleAgentManagementUnitSettings) getWorkforcemanagementSelfscheduleSettings()

Agent gets the self-schedule management unit settings.



Wraps GET /api/v2/workforcemanagement/selfschedule/settings  

Requires ANY permissions: 

* wfm:agentSelfScheduleSettings:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementSelfscheduleSettings() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementSelfscheduleSettings was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**SelfScheduleAgentManagementUnitSettings**](SelfScheduleAgentManagementUnitSettings)


## getWorkforcemanagementShifttrades



> [ShiftTradeListResponse](ShiftTradeListResponse) getWorkforcemanagementShifttrades()

Gets all of my shift trades

Deprecated. Use new route instead (/shifttrading/trades/mine/query/jobs)



Wraps GET /api/v2/workforcemanagement/shifttrades  

Requires ANY permissions: 

* wfm:shiftTradeRequest:edit
* wfm:shiftTradeRequest:view
* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementShifttrades() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementShifttrades was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**ShiftTradeListResponse**](ShiftTradeListResponse)


## getWorkforcemanagementShifttradingTradeJob



> [ShiftTradeUpdateTradeJobResponse](ShiftTradeUpdateTradeJobResponse) getWorkforcemanagementShifttradingTradeJob(tradeId, jobId)

View result of update trade operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/shifttrading/trades/{tradeId}/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let tradeId: String = "" // The ID of the shift trade to update
let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementShifttradingTradeJob(tradeId: tradeId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementShifttradingTradeJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tradeId** | **String**| The ID of the shift trade to update | |
| **jobId** | **String**| The ID of the job | |


### Return type

[**ShiftTradeUpdateTradeJobResponse**](ShiftTradeUpdateTradeJobResponse)


## getWorkforcemanagementShifttradingTradeMatchJob



> [ShiftTradeMatchTradeJobResponse](ShiftTradeMatchTradeJobResponse) getWorkforcemanagementShifttradingTradeMatchJob(tradeId, jobId)

View result of match shift trade operation. Only the receiving user who started the operation can query the status.

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/shifttrading/trades/{tradeId}/match/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let tradeId: String = "" // The ID of the shift trade to update
let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementShifttradingTradeMatchJob(tradeId: tradeId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementShifttradingTradeMatchJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tradeId** | **String**| The ID of the shift trade to update | |
| **jobId** | **String**| The ID of the job | |


### Return type

[**ShiftTradeMatchTradeJobResponse**](ShiftTradeMatchTradeJobResponse)


## getWorkforcemanagementShifttradingTradeStateJob



> [ShiftTradeUpdateTradeStateJobResponse](ShiftTradeUpdateTradeStateJobResponse) getWorkforcemanagementShifttradingTradeStateJob(tradeId, jobId)

View result of update trade state operation. Only the user who started the operation can query the status.

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/shifttrading/trades/{tradeId}/state/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let tradeId: String = "" // The ID of the shift trade to update
let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementShifttradingTradeStateJob(tradeId: tradeId, jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementShifttradingTradeStateJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tradeId** | **String**| The ID of the shift trade to update | |
| **jobId** | **String**| The ID of the job | |


### Return type

[**ShiftTradeUpdateTradeStateJobResponse**](ShiftTradeUpdateTradeStateJobResponse)


## getWorkforcemanagementShifttradingTradesJob



> [ShiftTradeAddTradeJobResponse](ShiftTradeAddTradeJobResponse) getWorkforcemanagementShifttradingTradesJob(jobId)

View result of create trade operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/shifttrading/trades/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementShifttradingTradesJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementShifttradingTradesJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the job | |


### Return type

[**ShiftTradeAddTradeJobResponse**](ShiftTradeAddTradeJobResponse)


## getWorkforcemanagementShifttradingTradesMineQueryJob



> [ShiftTradeQueryAgentTradesJobResponse](ShiftTradeQueryAgentTradesJobResponse) getWorkforcemanagementShifttradingTradesMineQueryJob(jobId)

View results of retrieve all my shift trade operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/shifttrading/trades/mine/query/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementShifttradingTradesMineQueryJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementShifttradingTradesMineQueryJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the job | |


### Return type

[**ShiftTradeQueryAgentTradesJobResponse**](ShiftTradeQueryAgentTradesJobResponse)


## getWorkforcemanagementShrinkageJob



> [WfmHistoricalShrinkageResponse](WfmHistoricalShrinkageResponse) getWorkforcemanagementShrinkageJob(jobId)

Request to fetch the status of the historical shrinkage query



Wraps GET /api/v2/workforcemanagement/shrinkage/jobs/{jobId}  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // jobId

// Code example
WorkforceManagementAPI.getWorkforcemanagementShrinkageJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementShrinkageJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| jobId | |


### Return type

[**WfmHistoricalShrinkageResponse**](WfmHistoricalShrinkageResponse)


## getWorkforcemanagementTeamAdherence



> [UserScheduleAdherenceListing](UserScheduleAdherenceListing) getWorkforcemanagementTeamAdherence(teamId)

Get a list of user schedule adherence records for the requested team



Wraps GET /api/v2/workforcemanagement/teams/{teamId}/adherence  

Requires ANY permissions: 

* wfm:realtimeAdherence:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let teamId: String = "" // The ID of the team

// Code example
WorkforceManagementAPI.getWorkforcemanagementTeamAdherence(teamId: teamId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementTeamAdherence was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **teamId** | **String**| The ID of the team | |


### Return type

[**UserScheduleAdherenceListing**](UserScheduleAdherenceListing)


## getWorkforcemanagementTimeoffbalanceJob



> [TimeOffBalanceJobResponse](TimeOffBalanceJobResponse) getWorkforcemanagementTimeoffbalanceJob(jobId)

Query the results of time off types job



Wraps GET /api/v2/workforcemanagement/timeoffbalance/jobs/{jobId}  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the job.

// Code example
WorkforceManagementAPI.getWorkforcemanagementTimeoffbalanceJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementTimeoffbalanceJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the job. | |


### Return type

[**TimeOffBalanceJobResponse**](TimeOffBalanceJobResponse)


## getWorkforcemanagementTimeoffrequest



> [TimeOffRequestResponse](TimeOffRequestResponse) getWorkforcemanagementTimeoffrequest(timeOffRequestId)

Get a time off request for the current user



Wraps GET /api/v2/workforcemanagement/timeoffrequests/{timeOffRequestId}  

Requires ANY permissions: 

* wfm:agentSchedule:view
* wfm:agentTimeOffRequest:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let timeOffRequestId: String = "" // The ID of the time off request

// Code example
WorkforceManagementAPI.getWorkforcemanagementTimeoffrequest(timeOffRequestId: timeOffRequestId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementTimeoffrequest was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **timeOffRequestId** | **String**| The ID of the time off request | |


### Return type

[**TimeOffRequestResponse**](TimeOffRequestResponse)


## getWorkforcemanagementTimeoffrequestWaitlistpositions



> [WaitlistPositionListing](WaitlistPositionListing) getWorkforcemanagementTimeoffrequestWaitlistpositions(timeOffRequestId)

Get the daily waitlist positions of a time off request for the current user



Wraps GET /api/v2/workforcemanagement/timeoffrequests/{timeOffRequestId}/waitlistpositions  

Requires ANY permissions: 

* wfm:agentTimeOffRequest:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let timeOffRequestId: String = "" // The ID of the time off request

// Code example
WorkforceManagementAPI.getWorkforcemanagementTimeoffrequestWaitlistpositions(timeOffRequestId: timeOffRequestId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementTimeoffrequestWaitlistpositions was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **timeOffRequestId** | **String**| The ID of the time off request | |


### Return type

[**WaitlistPositionListing**](WaitlistPositionListing)


## getWorkforcemanagementTimeoffrequests



> [TimeOffRequestList](TimeOffRequestList) getWorkforcemanagementTimeoffrequests()

Get a list of time off requests for the current user



Wraps GET /api/v2/workforcemanagement/timeoffrequests  

Requires ANY permissions: 

* wfm:agentSchedule:view
* wfm:agentTimeOffRequest:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementTimeoffrequests() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementTimeoffrequests was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**TimeOffRequestList**](TimeOffRequestList)


## getWorkforcemanagementTimeoffrequestsEvaluateJob



> [EvaluateTimeOffResponse](EvaluateTimeOffResponse) getWorkforcemanagementTimeoffrequestsEvaluateJob(jobId)

Query the status of time-off request evaluation job operation. Only the user who started the operation can query the status

Job details are only retained if the initial request returned a 202 ACCEPTED response



Wraps GET /api/v2/workforcemanagement/timeoffrequests/evaluate/jobs/{jobId}  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The job id.

// Code example
WorkforceManagementAPI.getWorkforcemanagementTimeoffrequestsEvaluateJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementTimeoffrequestsEvaluateJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The job id. | |


### Return type

[**EvaluateTimeOffResponse**](EvaluateTimeOffResponse)


## getWorkforcemanagementUnavailabletimesSettings



> [ManagementUnitAvailabilitySettingsResponse](ManagementUnitAvailabilitySettingsResponse) getWorkforcemanagementUnavailabletimesSettings()

Get availability management unit&#39;s settings for agent



Wraps GET /api/v2/workforcemanagement/unavailabletimes/settings  

Requires ANY permissions: 

* wfm:agentUnavailableTimes:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementUnavailabletimesSettings() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementUnavailabletimesSettings was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**ManagementUnitAvailabilitySettingsResponse**](ManagementUnitAvailabilitySettingsResponse)


## getWorkforcemanagementUnavailabletimesValidationJob



> [QueryAgentUnavailableTimesValidationJobResponse](QueryAgentUnavailableTimesValidationJobResponse) getWorkforcemanagementUnavailabletimesValidationJob(jobId)

Query agent unavailable times validation job



Wraps GET /api/v2/workforcemanagement/unavailabletimes/validation/jobs/{jobId}  

Requires ANY permissions: 

* wfm:agentUnavailableTimes:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The ID of the job

// Code example
WorkforceManagementAPI.getWorkforcemanagementUnavailabletimesValidationJob(jobId: jobId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementUnavailabletimesValidationJob was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The ID of the job | |


### Return type

[**QueryAgentUnavailableTimesValidationJobResponse**](QueryAgentUnavailableTimesValidationJobResponse)


## getWorkforcemanagementUserWorkplanbidranks



> [WorkPlanBidRanks](WorkPlanBidRanks) getWorkforcemanagementUserWorkplanbidranks(userId)

Get work plan bid ranks for a user



Wraps GET /api/v2/workforcemanagement/users/{userId}/workplanbidranks  

Requires ANY permissions: 

* wfm:workPlanBid:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let userId: String = "" // The userId to whom the work plan bid ranks apply.

// Code example
WorkforceManagementAPI.getWorkforcemanagementUserWorkplanbidranks(userId: userId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementUserWorkplanbidranks was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **userId** | **String**| The userId to whom the work plan bid ranks apply. | |


### Return type

[**WorkPlanBidRanks**](WorkPlanBidRanks)


## getWorkforcemanagementWorkplanbidPreferences



> [AgentWorkPlanBiddingPreferenceResponse](AgentWorkPlanBiddingPreferenceResponse) getWorkforcemanagementWorkplanbidPreferences(bidId)

Gets an agent&#39;s work plan bidding preference



Wraps GET /api/v2/workforcemanagement/workplanbids/{bidId}/preferences  

Requires ANY permissions: 

* wfm:agentWorkPlanBid:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let bidId: String = "" // The ID of the work plan bid

// Code example
WorkforceManagementAPI.getWorkforcemanagementWorkplanbidPreferences(bidId: bidId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementWorkplanbidPreferences was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bidId** | **String**| The ID of the work plan bid | |


### Return type

[**AgentWorkPlanBiddingPreferenceResponse**](AgentWorkPlanBiddingPreferenceResponse)


## getWorkforcemanagementWorkplanbidWorkplans



> [AgentWorkPlanListResponse](AgentWorkPlanListResponse) getWorkforcemanagementWorkplanbidWorkplans(bidId)

Gets an agent&#39;s work plans for a bid



Wraps GET /api/v2/workforcemanagement/workplanbids/{bidId}/workplans  

Requires ANY permissions: 

* wfm:agentWorkPlanBid:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let bidId: String = "" // The ID of the work plan bid

// Code example
WorkforceManagementAPI.getWorkforcemanagementWorkplanbidWorkplans(bidId: bidId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementWorkplanbidWorkplans was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bidId** | **String**| The ID of the work plan bid | |


### Return type

[**AgentWorkPlanListResponse**](AgentWorkPlanListResponse)


## getWorkforcemanagementWorkplanbids



> [AgentWorkPlanBids](AgentWorkPlanBids) getWorkforcemanagementWorkplanbids()

Gets the list of work plan bids that belong to an agent



Wraps GET /api/v2/workforcemanagement/workplanbids  

Requires ANY permissions: 

* wfm:agentWorkPlanBid:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"


// Code example
WorkforceManagementAPI.getWorkforcemanagementWorkplanbids() { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.getWorkforcemanagementWorkplanbids was successful")
        dump(response)
    }
}
```

### Parameters

This endpoint does not require any parameters.


### Return type

[**AgentWorkPlanBids**](AgentWorkPlanBids)


## patchWorkforcemanagementAdherenceAdjustment



> [CurrentAgentAdherenceAdjustment](CurrentAgentAdherenceAdjustment) patchWorkforcemanagementAdherenceAdjustment(adjustmentId, body)

Update an adherence adjustment for the current user



Wraps PATCH /api/v2/workforcemanagement/adherence/adjustments/{adjustmentId}  

Requires ANY permissions: 

* wfm:agentAdherenceAdjustments:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let adjustmentId: String = "" // The ID of the adherence adjustment to update
let body: UpdateAdherenceAdjustmentAgentRequest = new UpdateAdherenceAdjustmentAgentRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementAdherenceAdjustment(adjustmentId: adjustmentId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementAdherenceAdjustment was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **adjustmentId** | **String**| The ID of the adherence adjustment to update | |
| **body** | [**UpdateAdherenceAdjustmentAgentRequest**](UpdateAdherenceAdjustmentAgentRequest)| body | |


### Return type

[**CurrentAgentAdherenceAdjustment**](CurrentAgentAdherenceAdjustment)


## patchWorkforcemanagementAgentAdherenceAdjustment



> [AdherenceAdjustment](AdherenceAdjustment) patchWorkforcemanagementAgentAdherenceAdjustment(agentId, adjustmentId, body)

Update an adherence adjustment for the requested agent



Wraps PATCH /api/v2/workforcemanagement/agents/{agentId}/adherence/adjustments/{adjustmentId}  

Requires ANY permissions: 

* wfm:adherenceAdjustments:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent
let adjustmentId: String = "" // The ID of the adherence adjustment
let body: UpdateAdherenceAdjustmentAdminRequest = new UpdateAdherenceAdjustmentAdminRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementAgentAdherenceAdjustment(agentId: agentId, adjustmentId: adjustmentId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementAgentAdherenceAdjustment was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent | |
| **adjustmentId** | **String**| The ID of the adherence adjustment | |
| **body** | [**UpdateAdherenceAdjustmentAdminRequest**](UpdateAdherenceAdjustmentAdminRequest)| body | |


### Return type

[**AdherenceAdjustment**](AdherenceAdjustment)


## patchWorkforcemanagementAgentAdherenceExplanation



> [AdherenceExplanationAsyncResponse](AdherenceExplanationAsyncResponse) patchWorkforcemanagementAgentAdherenceExplanation(agentId, explanationId, body)

Update an adherence explanation



Wraps PATCH /api/v2/workforcemanagement/agents/{agentId}/adherence/explanations/{explanationId}  

Requires ANY permissions: 

* wfm:adherenceExplanation:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent to query
let explanationId: String = "" // The ID of the explanation to update
let body: UpdateAdherenceExplanationStatusRequest = new UpdateAdherenceExplanationStatusRequest(...) // The request body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementAgentAdherenceExplanation(agentId: agentId, explanationId: explanationId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementAgentAdherenceExplanation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent to query | |
| **explanationId** | **String**| The ID of the explanation to update | |
| **body** | [**UpdateAdherenceExplanationStatusRequest**](UpdateAdherenceExplanationStatusRequest)| The request body | |


### Return type

[**AdherenceExplanationAsyncResponse**](AdherenceExplanationAsyncResponse)


## patchWorkforcemanagementAgentUnavailabletimes



> [BulkUpdateAgentUnavailableTimesResponse](BulkUpdateAgentUnavailableTimesResponse) patchWorkforcemanagementAgentUnavailabletimes(agentId, body)

Update unavailable times for the requested agent

Large requests will be partitioned into multiple internal processing batches. Validation will occur against each internal batch independently rather than against the final combined state represented by the entire request



Wraps PATCH /api/v2/workforcemanagement/agents/{agentId}/unavailabletimes  

Requires ANY permissions: 

* wfm:unavailableTimes:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent
let body: UpdateUnavailableTimesRequest = new UpdateUnavailableTimesRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementAgentUnavailabletimes(agentId: agentId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementAgentUnavailabletimes was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent | |
| **body** | [**UpdateUnavailableTimesRequest**](UpdateUnavailableTimesRequest)| body | |


### Return type

[**BulkUpdateAgentUnavailableTimesResponse**](BulkUpdateAgentUnavailableTimesResponse)


## patchWorkforcemanagementAlternativeshiftsTrade



> [AlternativeShiftTradeResponse](AlternativeShiftTradeResponse) patchWorkforcemanagementAlternativeshiftsTrade(tradeId, body)

Update my alternative shifts trade by trade ID



Wraps PATCH /api/v2/workforcemanagement/alternativeshifts/trades/{tradeId}  

Requires ANY permissions: 

* wfm:agentAlternativeShift:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let tradeId: String = "" // The ID of the alternative shift trade
let body: AgentUpdateAlternativeShiftTradeRequest = new AgentUpdateAlternativeShiftTradeRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementAlternativeshiftsTrade(tradeId: tradeId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementAlternativeshiftsTrade was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tradeId** | **String**| The ID of the alternative shift trade | |
| **body** | [**AgentUpdateAlternativeShiftTradeRequest**](AgentUpdateAlternativeShiftTradeRequest)| body | |


### Return type

[**AlternativeShiftTradeResponse**](AlternativeShiftTradeResponse)


## patchWorkforcemanagementAlternativeshiftsTradesStateJobs



> [AlternativeShiftAsyncResponse](AlternativeShiftAsyncResponse) patchWorkforcemanagementAlternativeshiftsTradesStateJobs(body)

Bulk update alternative shift trade states



Wraps PATCH /api/v2/workforcemanagement/alternativeshifts/trades/state/jobs  

Requires ANY permissions: 

* wfm:alternativeShift:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AdminBulkUpdateAlternativeShiftTradeStateRequest = new AdminBulkUpdateAlternativeShiftTradeStateRequest(...) // The request body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementAlternativeshiftsTradesStateJobs(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementAlternativeshiftsTradesStateJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AdminBulkUpdateAlternativeShiftTradeStateRequest**](AdminBulkUpdateAlternativeShiftTradeStateRequest)| The request body | |


### Return type

[**AlternativeShiftAsyncResponse**](AlternativeShiftAsyncResponse)


## patchWorkforcemanagementBusinessunit



> [BusinessUnitResponse](BusinessUnitResponse) patchWorkforcemanagementBusinessunit(businessUnitId, body, includeSchedulingDefaultMessageSeverities)

Update business unit



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}  

Requires ALL permissions: 

* wfm:businessUnit:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit, or 'mine' for the business unit of the logged-in user.
let body: UpdateBusinessUnitRequest = new UpdateBusinessUnitRequest(...) // body
let includeSchedulingDefaultMessageSeverities: Bool = true // Whether to include scheduling default message severities

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunit(businessUnitId: businessUnitId, body: body, includeSchedulingDefaultMessageSeverities: includeSchedulingDefaultMessageSeverities) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunit was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit, or 'mine' for the business unit of the logged-in user. | |
| **body** | [**UpdateBusinessUnitRequest**](UpdateBusinessUnitRequest)| body | |
| **includeSchedulingDefaultMessageSeverities** | **Bool**| Whether to include scheduling default message severities | [optional] |


### Return type

[**BusinessUnitResponse**](BusinessUnitResponse)


## patchWorkforcemanagementBusinessunitActivitycode



> [BusinessUnitActivityCode](BusinessUnitActivityCode) patchWorkforcemanagementBusinessunitActivitycode(businessUnitId, activityCodeId, body)

Update an activity code



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/activitycodes/{activityCodeId}  

Requires ANY permissions: 

* wfm:activityCode:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit, or 'mine' for the business unit of the logged-in user.
let activityCodeId: String = "" // The ID of the activity code to update
let body: UpdateActivityCodeRequest = new UpdateActivityCodeRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitActivitycode(businessUnitId: businessUnitId, activityCodeId: activityCodeId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitActivitycode was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit, or 'mine' for the business unit of the logged-in user. | |
| **activityCodeId** | **String**| The ID of the activity code to update | |
| **body** | [**UpdateActivityCodeRequest**](UpdateActivityCodeRequest)| body | |


### Return type

[**BusinessUnitActivityCode**](BusinessUnitActivityCode)


## patchWorkforcemanagementBusinessunitActivitycodesBulk



> [BulkUpdateActivityCodeResponse](BulkUpdateActivityCodeResponse) patchWorkforcemanagementBusinessunitActivitycodesBulk(businessUnitId, body)

Update multiple activity codes



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/activitycodes/bulk  

Requires ANY permissions: 

* wfm:activityCodes:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit, or 'mine' for the business unit of the logged-in user.
let body: BulkUpdateActivityCodeRequest = new BulkUpdateActivityCodeRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitActivitycodesBulk(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitActivitycodesBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit, or 'mine' for the business unit of the logged-in user. | |
| **body** | [**BulkUpdateActivityCodeRequest**](BulkUpdateActivityCodeRequest)| body | |


### Return type

[**BulkUpdateActivityCodeResponse**](BulkUpdateActivityCodeResponse)


## patchWorkforcemanagementBusinessunitActivityplan



> [ActivityPlanResponse](ActivityPlanResponse) patchWorkforcemanagementBusinessunitActivityplan(businessUnitId, activityPlanId, body)

Update an activity plan

If a job associated with the activity plan is in &#39;Processing&#39; state the activity plan cannot be updated



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}  

Requires ANY permissions: 

* wfm:activityPlan:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan to update
let body: UpdateActivityPlanRequest = new UpdateActivityPlanRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitActivityplan(businessUnitId: businessUnitId, activityPlanId: activityPlanId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitActivityplan was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan to update | |
| **body** | [**UpdateActivityPlanRequest**](UpdateActivityPlanRequest)| body | |


### Return type

[**ActivityPlanResponse**](ActivityPlanResponse)


## patchWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk



> [AdherenceAdjustmentsListing](AdherenceAdjustmentsListing) patchWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk(businessUnitId, body)

Update adherence adjustments in bulk for a business unit



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/bulk  

Requires ANY permissions: 

* wfm:adherenceAdjustments:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: UpdateAdherenceAdjustmentsBulkRequest = new UpdateAdherenceAdjustmentsBulkRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitAdherenceAdjustmentsBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**UpdateAdherenceAdjustmentsBulkRequest**](UpdateAdherenceAdjustmentsBulkRequest)| body | |


### Return type

[**AdherenceAdjustmentsListing**](AdherenceAdjustmentsListing)


## patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode



> [AdherenceAdjustmentsReasonCode](AdherenceAdjustmentsReasonCode) patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode(businessUnitId, reasonCodeId, body)

Update an adherence adjustment reason code for a business unit



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/reasoncodes/{reasonCodeId}  

Requires ANY permissions: 

* wfm:adherenceAdjustmentsReasonCodes:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let reasonCodeId: String = "" // The ID of the reason code to update
let body: UpdateAdherenceAdjustmentsReasonCodeRequest = new UpdateAdherenceAdjustmentsReasonCodeRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode(businessUnitId: businessUnitId, reasonCodeId: reasonCodeId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncode was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **reasonCodeId** | **String**| The ID of the reason code to update | |
| **body** | [**UpdateAdherenceAdjustmentsReasonCodeRequest**](UpdateAdherenceAdjustmentsReasonCodeRequest)| body | |


### Return type

[**AdherenceAdjustmentsReasonCode**](AdherenceAdjustmentsReasonCode)


## patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk



> [AdherenceAdjustmentsReasonCodesListing](AdherenceAdjustmentsReasonCodesListing) patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk(businessUnitId, body)

Update adherence adjustment reason codes in bulk for a business unit



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/reasoncodes/bulk  

Requires ANY permissions: 

* wfm:adherenceAdjustmentsReasonCodes:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: UpdateAdherenceAdjustmentsReasonCodesBulkRequest = new UpdateAdherenceAdjustmentsReasonCodesBulkRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**UpdateAdherenceAdjustmentsReasonCodesBulkRequest**](UpdateAdherenceAdjustmentsReasonCodesBulkRequest)| body | |


### Return type

[**AdherenceAdjustmentsReasonCodesListing**](AdherenceAdjustmentsReasonCodesListing)


## patchWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings



> [BuAdherenceAdjustmentsSettings](BuAdherenceAdjustmentsSettings) patchWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings(businessUnitId, body)

Update adherence adjustments settings for a business unit



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/settings  

Requires ANY permissions: 

* wfm:adherenceAdjustmentsSettings:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: UpdateBuAdherenceAdjustmentsSettingsRequest = new UpdateBuAdherenceAdjustmentsSettingsRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitAdherenceAdjustmentsSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**UpdateBuAdherenceAdjustmentsSettingsRequest**](UpdateBuAdherenceAdjustmentsSettingsRequest)| body | |


### Return type

[**BuAdherenceAdjustmentsSettings**](BuAdherenceAdjustmentsSettings)


## patchWorkforcemanagementBusinessunitAlternativeshiftsSettings



> [AlternativeShiftBuSettingsResponse](AlternativeShiftBuSettingsResponse) patchWorkforcemanagementBusinessunitAlternativeshiftsSettings(businessUnitId, body)

Update alternative shifts settings for a business unit



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/alternativeshifts/settings  

Requires ANY permissions: 

* wfm:businessUnit:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: UpdateAlternativeShiftBuSettingsRequest = new UpdateAlternativeShiftBuSettingsRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitAlternativeshiftsSettings(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitAlternativeshiftsSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**UpdateAlternativeShiftBuSettingsRequest**](UpdateAlternativeShiftBuSettingsRequest)| body | |


### Return type

[**AlternativeShiftBuSettingsResponse**](AlternativeShiftBuSettingsResponse)


## patchWorkforcemanagementBusinessunitCapacityplan



> [CapacityPlanResponse](CapacityPlanResponse) patchWorkforcemanagementBusinessunitCapacityplan(businessUnitId, capacityPlanId, body)

Update a capacity plan configuration



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/{capacityPlanId}  

Requires ANY permissions: 

* wfm:capacityPlan:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let capacityPlanId: String = "" // The ID of the capacity plan
let body: UpdateCapacityPlanRequest = new UpdateCapacityPlanRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitCapacityplan(businessUnitId: businessUnitId, capacityPlanId: capacityPlanId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitCapacityplan was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **capacityPlanId** | **String**| The ID of the capacity plan | |
| **body** | [**UpdateCapacityPlanRequest**](UpdateCapacityPlanRequest)| body | |


### Return type

[**CapacityPlanResponse**](CapacityPlanResponse)


## patchWorkforcemanagementBusinessunitMinimumstaffingSettings



> [MinimumStaffingResponse](MinimumStaffingResponse) patchWorkforcemanagementBusinessunitMinimumstaffingSettings(businessUnitId, body)

Update minimum staffing settings for a business unit



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/minimumstaffing/settings  

Requires ANY permissions: 

* wfm:minimumStaffingSettings:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: MinimumStaffingRequest = new MinimumStaffingRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitMinimumstaffingSettings(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitMinimumstaffingSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**MinimumStaffingRequest**](MinimumStaffingRequest)| body | |


### Return type

[**MinimumStaffingResponse**](MinimumStaffingResponse)


## patchWorkforcemanagementBusinessunitOpportunity



> [OpportunityResult](OpportunityResult) patchWorkforcemanagementBusinessunitOpportunity(businessUnitId, opportunityId, body)

Update the opportunity

Only opportunities with Draft status can be updated.



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/opportunities/{opportunityId}  

Requires ANY permissions: 

* wfm:opportunity:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let opportunityId: String = "" // The ID of the opportunity
let body: PatchOpportunityRequest = new PatchOpportunityRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitOpportunity(businessUnitId: businessUnitId, opportunityId: opportunityId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitOpportunity was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **opportunityId** | **String**| The ID of the opportunity | |
| **body** | [**PatchOpportunityRequest**](PatchOpportunityRequest)| body | |


### Return type

[**OpportunityResult**](OpportunityResult)


## patchWorkforcemanagementBusinessunitPlanninggroup



> [PlanningGroup](PlanningGroup) patchWorkforcemanagementBusinessunitPlanninggroup(businessUnitId, planningGroupId, body)

Updates the planning group

If the request body contains queue references in route paths, routing:queue:view is required in each referenced queue&#39;s division.



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/planninggroups/{planningGroupId}  

Requires ALL permissions: 

* wfm:planningGroup:edit
* routing:queue:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit.
let planningGroupId: String = "" // The ID of a planning group to update
let body: UpdatePlanningGroupRequest = new UpdatePlanningGroupRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitPlanninggroup(businessUnitId: businessUnitId, planningGroupId: planningGroupId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitPlanninggroup was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit. | |
| **planningGroupId** | **String**| The ID of a planning group to update | |
| **body** | [**UpdatePlanningGroupRequest**](UpdatePlanningGroupRequest)| body | |


### Return type

[**PlanningGroup**](PlanningGroup)


## patchWorkforcemanagementBusinessunitSchedulebid



> [ScheduleBid](ScheduleBid) patchWorkforcemanagementBusinessunitSchedulebid(businessUnitId, bidId, body)

Update a schedule bid



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/{bidId}  

Requires ANY permissions: 

* wfm:scheduleBid:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the schedule bid
let body: UpdateScheduleBid = new UpdateScheduleBid(...) // The schedule bid to be updated

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitSchedulebid(businessUnitId: businessUnitId, bidId: bidId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitSchedulebid was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the schedule bid | |
| **body** | [**UpdateScheduleBid**](UpdateScheduleBid)| The schedule bid to be updated | |


### Return type

[**ScheduleBid**](ScheduleBid)


## patchWorkforcemanagementBusinessunitSchedulebidGroup



> [ScheduleBidGroupResponse](ScheduleBidGroupResponse) patchWorkforcemanagementBusinessunitSchedulebidGroup(businessUnitId, bidId, bidGroupId, body)

Update a schedule bid group by bid group Id



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/{bidId}/groups/{bidGroupId}  

Requires ANY permissions: 

* wfm:scheduleBidGroup:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the schedule bid associated with the bid groups
let bidGroupId: String = "" // Schedule Bid Group id
let body: ScheduleBidGroupUpdate = new ScheduleBidGroupUpdate(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitSchedulebidGroup(businessUnitId: businessUnitId, bidId: bidId, bidGroupId: bidGroupId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitSchedulebidGroup was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the schedule bid associated with the bid groups | |
| **bidGroupId** | **String**| Schedule Bid Group id | |
| **body** | [**ScheduleBidGroupUpdate**](ScheduleBidGroupUpdate)| body | |


### Return type

[**ScheduleBidGroupResponse**](ScheduleBidGroupResponse)


## patchWorkforcemanagementBusinessunitSchedulebidGroupPreferences



> [AdminAgentScheduleBidPreferenceResponse](AdminAgentScheduleBidPreferenceResponse) patchWorkforcemanagementBusinessunitSchedulebidGroupPreferences(businessUnitId, bidId, bidGroupId, body)

Overrides the assigned schedule bid for the specified agents



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/{bidId}/groups/{bidGroupId}/preferences  

Requires ANY permissions: 

* wfm:scheduleBidGroup:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the schedule bid associated with the bid groups
let bidGroupId: String = "" // The ID of the schedule bid group
let body: AgentsBidAssignedScheduleSetOverrideRequest = new AgentsBidAssignedScheduleSetOverrideRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitSchedulebidGroupPreferences(businessUnitId: businessUnitId, bidId: bidId, bidGroupId: bidGroupId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitSchedulebidGroupPreferences was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the schedule bid associated with the bid groups | |
| **bidGroupId** | **String**| The ID of the schedule bid group | |
| **body** | [**AgentsBidAssignedScheduleSetOverrideRequest**](AgentsBidAssignedScheduleSetOverrideRequest)| body | |


### Return type

[**AdminAgentScheduleBidPreferenceResponse**](AdminAgentScheduleBidPreferenceResponse)


## patchWorkforcemanagementBusinessunitSchedulerSettings



> [BuSchedulerSettingsResponse](BuSchedulerSettingsResponse) patchWorkforcemanagementBusinessunitSchedulerSettings(businessUnitId, body)

Update scheduler settings for a business unit



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/scheduler/settings  

Requires ANY permissions: 

* wfm:schedulerSettings:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BuSchedulerSettingsRequest = new BuSchedulerSettingsRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitSchedulerSettings(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitSchedulerSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BuSchedulerSettingsRequest**](BuSchedulerSettingsRequest)| body | |


### Return type

[**BuSchedulerSettingsResponse**](BuSchedulerSettingsResponse)


## patchWorkforcemanagementBusinessunitSchedulingRun



> Void patchWorkforcemanagementBusinessunitSchedulingRun(businessUnitId, runId, body)

Mark a schedule run as applied



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/scheduling/runs/{runId}  

Requires ANY permissions: 

* wfm:schedule:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let runId: String = "" // The ID of the schedule run
let body: PatchBuScheduleRunRequest = new PatchBuScheduleRunRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitSchedulingRun(businessUnitId: businessUnitId, runId: runId, body: body) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitSchedulingRun was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **runId** | **String**| The ID of the schedule run | |
| **body** | [**PatchBuScheduleRunRequest**](PatchBuScheduleRunRequest)| body | |


### Return type

`nil` (empty response body)


## patchWorkforcemanagementBusinessunitServicegoaltemplate



> [ServiceGoalTemplate](ServiceGoalTemplate) patchWorkforcemanagementBusinessunitServicegoaltemplate(businessUnitId, serviceGoalTemplateId, body)

Updates a service goal template



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/servicegoaltemplates/{serviceGoalTemplateId}  

Requires ANY permissions: 

* wfm:serviceGoalTemplate:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit.
let serviceGoalTemplateId: String = "" // The ID of a service goal template to update
let body: UpdateServiceGoalTemplate = new UpdateServiceGoalTemplate(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitServicegoaltemplate(businessUnitId: businessUnitId, serviceGoalTemplateId: serviceGoalTemplateId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitServicegoaltemplate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit. | |
| **serviceGoalTemplateId** | **String**| The ID of a service goal template to update | |
| **body** | [**UpdateServiceGoalTemplate**](UpdateServiceGoalTemplate)| body | |


### Return type

[**ServiceGoalTemplate**](ServiceGoalTemplate)


## patchWorkforcemanagementBusinessunitStaffinggroup



> [StaffingGroupResponse](StaffingGroupResponse) patchWorkforcemanagementBusinessunitStaffinggroup(businessUnitId, staffingGroupId, body)

Updates a staffing group



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/staffinggroups/{staffingGroupId}  

Requires ANY permissions: 

* wfm:staffingGroup:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let staffingGroupId: String = "" // The ID of the staffing group to update
let body: UpdateStaffingGroupRequest = new UpdateStaffingGroupRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitStaffinggroup(businessUnitId: businessUnitId, staffingGroupId: staffingGroupId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitStaffinggroup was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **staffingGroupId** | **String**| The ID of the staffing group to update | |
| **body** | [**UpdateStaffingGroupRequest**](UpdateStaffingGroupRequest)| body | |


### Return type

[**StaffingGroupResponse**](StaffingGroupResponse)


## patchWorkforcemanagementBusinessunitTimeoffplan



> [BuTimeOffPlanResponse](BuTimeOffPlanResponse) patchWorkforcemanagementBusinessunitTimeoffplan(businessUnitId, timeOffPlanId, body)

Updates a time-off plan



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans/{timeOffPlanId}  

Requires ANY permissions: 

* wfm:timeOffPlan:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffPlanId: String = "" // The ID of the time-off plan to update
let body: BuUpdateTimeOffPlanRequest = new BuUpdateTimeOffPlanRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitTimeoffplan(businessUnitId: businessUnitId, timeOffPlanId: timeOffPlanId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitTimeoffplan was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffPlanId** | **String**| The ID of the time-off plan to update | |
| **body** | [**BuUpdateTimeOffPlanRequest**](BuUpdateTimeOffPlanRequest)| body | |


### Return type

[**BuTimeOffPlanResponse**](BuTimeOffPlanResponse)


## patchWorkforcemanagementBusinessunitWorkplanbid



> [WorkPlanBid](WorkPlanBid) patchWorkforcemanagementBusinessunitWorkplanbid(businessUnitId, bidId, body)

Update work plan bid



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids/{bidId}  

Requires ANY permissions: 

* wfm:workPlanBid:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The id of the workplanbid
let body: UpdateWorkPlanBid = new UpdateWorkPlanBid(...) // The work plan bid to be updated

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitWorkplanbid(businessUnitId: businessUnitId, bidId: bidId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitWorkplanbid was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The id of the workplanbid | |
| **body** | [**UpdateWorkPlanBid**](UpdateWorkPlanBid)| The work plan bid to be updated | |


### Return type

[**WorkPlanBid**](WorkPlanBid)


## patchWorkforcemanagementBusinessunitWorkplanbidGroup



> [WorkPlanBidGroupResponse](WorkPlanBidGroupResponse) patchWorkforcemanagementBusinessunitWorkplanbidGroup(businessUnitId, bidId, bidGroupId, body)

Update a bid group by bid group Id



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids/{bidId}/groups/{bidGroupId}  

Requires ANY permissions: 

* wfm:workPlanBidGroup:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The work plan bid id of the bid groups
let bidGroupId: String = "" // Work Plan Bid Group id
let body: WorkPlanBidGroupUpdate = new WorkPlanBidGroupUpdate(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitWorkplanbidGroup(businessUnitId: businessUnitId, bidId: bidId, bidGroupId: bidGroupId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitWorkplanbidGroup was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The work plan bid id of the bid groups | |
| **bidGroupId** | **String**| Work Plan Bid Group id | |
| **body** | [**WorkPlanBidGroupUpdate**](WorkPlanBidGroupUpdate)| body | |


### Return type

[**WorkPlanBidGroupResponse**](WorkPlanBidGroupResponse)


## patchWorkforcemanagementBusinessunitWorkplanbidGroupPreferences



> [AdminAgentWorkPlanPreferenceResponse](AdminAgentWorkPlanPreferenceResponse) patchWorkforcemanagementBusinessunitWorkplanbidGroupPreferences(businessUnitId, bidId, bidGroupId, body)

Overrides the assigned work plan for the specified agents



Wraps PATCH /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids/{bidId}/groups/{bidGroupId}/preferences  

Requires ANY permissions: 

* wfm:workPlanBidGroup:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The work plan bid id of the bid groups
let bidGroupId: String = "" // The ID of the work plan bid group
let body: AgentsBidAssignedWorkPlanOverrideRequest = new AgentsBidAssignedWorkPlanOverrideRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementBusinessunitWorkplanbidGroupPreferences(businessUnitId: businessUnitId, bidId: bidId, bidGroupId: bidGroupId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementBusinessunitWorkplanbidGroupPreferences was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The work plan bid id of the bid groups | |
| **bidGroupId** | **String**| The ID of the work plan bid group | |
| **body** | [**AgentsBidAssignedWorkPlanOverrideRequest**](AgentsBidAssignedWorkPlanOverrideRequest)| body | |


### Return type

[**AdminAgentWorkPlanPreferenceResponse**](AdminAgentWorkPlanPreferenceResponse)


## patchWorkforcemanagementManagementunit



> [ManagementUnit](ManagementUnit) patchWorkforcemanagementManagementunit(managementUnitId, body)

Update the requested management unit



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}  

Requires ANY permissions: 

* wfm:managementUnit:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let body: UpdateManagementUnitRequest = new UpdateManagementUnitRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunit(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunit was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **body** | [**UpdateManagementUnitRequest**](UpdateManagementUnitRequest)| body | |


### Return type

[**ManagementUnit**](ManagementUnit)


## patchWorkforcemanagementManagementunitAgents



> Void patchWorkforcemanagementManagementunitAgents(managementUnitId, body)

Update agent configurations



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}/agents  

Requires ANY permissions: 

* wfm:agent:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let body: UpdateMuAgentsRequest = new UpdateMuAgentsRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunitAgents(managementUnitId: managementUnitId, body: body) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunitAgents was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **body** | [**UpdateMuAgentsRequest**](UpdateMuAgentsRequest)| body | |


### Return type

`nil` (empty response body)


## patchWorkforcemanagementManagementunitAgentsWorkplansBulk



> [UpdateMuAgentWorkPlansBatchResponse](UpdateMuAgentWorkPlansBatchResponse) patchWorkforcemanagementManagementunitAgentsWorkplansBulk(managementUnitId, body)

Updates agent work plan configuration



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}/agents/workplans/bulk  

Requires ANY permissions: 

* wfm:workPlan:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let body: UpdateMuAgentWorkPlansBatchRequest = new UpdateMuAgentWorkPlansBatchRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunitAgentsWorkplansBulk(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunitAgentsWorkplansBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **body** | [**UpdateMuAgentWorkPlansBatchRequest**](UpdateMuAgentWorkPlansBatchRequest)| body | |


### Return type

[**UpdateMuAgentWorkPlansBatchResponse**](UpdateMuAgentWorkPlansBatchResponse)


## patchWorkforcemanagementManagementunitSelfscheduleSettings



> [SelfScheduleManagementUnitSettings](SelfScheduleManagementUnitSettings) patchWorkforcemanagementManagementunitSelfscheduleSettings(managementUnitId, body)

Update admin self-scheduling settings for a management unit



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}/selfschedule/settings  

Requires ANY permissions: 

* wfm:selfScheduleSettings:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit
let body: SelfScheduleManagementUnitSettingsRequest = new SelfScheduleManagementUnitSettingsRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunitSelfscheduleSettings(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunitSelfscheduleSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |
| **body** | [**SelfScheduleManagementUnitSettingsRequest**](SelfScheduleManagementUnitSettingsRequest)| body | |


### Return type

[**SelfScheduleManagementUnitSettings**](SelfScheduleManagementUnitSettings)


## patchWorkforcemanagementManagementunitTimeofflimit



> [TimeOffLimit](TimeOffLimit) patchWorkforcemanagementManagementunitTimeofflimit(managementUnitId, timeOffLimitId, body)

Updates a time off limit object.

Updates time off limit object properties, but not daily values. Deprecated: Updating defaultLimitMinutes is no longer supported



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeofflimits/{timeOffLimitId}  

Requires ANY permissions: 

* wfm:timeOffLimit:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let timeOffLimitId: String = "" // The id of time off limit object to update
let body: UpdateTimeOffLimitRequest = new UpdateTimeOffLimitRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunitTimeofflimit(managementUnitId: managementUnitId, timeOffLimitId: timeOffLimitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunitTimeofflimit was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **timeOffLimitId** | **String**| The id of time off limit object to update | |
| **body** | [**UpdateTimeOffLimitRequest**](UpdateTimeOffLimitRequest)| body | |


### Return type

[**TimeOffLimit**](TimeOffLimit)


## patchWorkforcemanagementManagementunitTimeoffplan



> [TimeOffPlan](TimeOffPlan) patchWorkforcemanagementManagementunitTimeoffplan(managementUnitId, timeOffPlanId, body)

Updates a time off plan. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans/{timeOffPlanId} instead



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeoffplans/{timeOffPlanId}  

Requires ANY permissions: 

* wfm:timeOffPlan:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit
let timeOffPlanId: String = "" // The ID of the time off plan to update
let body: UpdateTimeOffPlanRequest = new UpdateTimeOffPlanRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunitTimeoffplan(managementUnitId: managementUnitId, timeOffPlanId: timeOffPlanId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunitTimeoffplan was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |
| **timeOffPlanId** | **String**| The ID of the time off plan to update | |
| **body** | [**UpdateTimeOffPlanRequest**](UpdateTimeOffPlanRequest)| body | |


### Return type

[**TimeOffPlan**](TimeOffPlan)


## patchWorkforcemanagementManagementunitTimeoffrequestUserIntegrationstatus



> [UserTimeOffIntegrationStatusResponse](UserTimeOffIntegrationStatusResponse) patchWorkforcemanagementManagementunitTimeoffrequestUserIntegrationstatus(managementUnitId, timeOffRequestId, userId, body)

Set integration status for a time off request.



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeoffrequests/{timeOffRequestId}/users/{userId}/integrationstatus  

Requires ANY permissions: 

* wfm:timeOffRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let timeOffRequestId: String = "" // The ID of the time off request.
let userId: String = "" // The ID of user to whom the time off request belongs.
let body: SetTimeOffIntegrationStatusRequest = new SetTimeOffIntegrationStatusRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunitTimeoffrequestUserIntegrationstatus(managementUnitId: managementUnitId, timeOffRequestId: timeOffRequestId, userId: userId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunitTimeoffrequestUserIntegrationstatus was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **timeOffRequestId** | **String**| The ID of the time off request. | |
| **userId** | **String**| The ID of user to whom the time off request belongs. | |
| **body** | [**SetTimeOffIntegrationStatusRequest**](SetTimeOffIntegrationStatusRequest)| body | |


### Return type

[**UserTimeOffIntegrationStatusResponse**](UserTimeOffIntegrationStatusResponse)


## patchWorkforcemanagementManagementunitUnavailabletimesSettings



> [ManagementUnitAvailabilitySettingsResponse](ManagementUnitAvailabilitySettingsResponse) patchWorkforcemanagementManagementunitUnavailabletimesSettings(managementUnitId, body)

Update management unit availability settings



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}/unavailabletimes/settings  

Requires ANY permissions: 

* wfm:managementUnit:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit
let body: UpdateManagementUnitsSettingsRequest = new UpdateManagementUnitsSettingsRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunitUnavailabletimesSettings(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunitUnavailabletimesSettings was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |
| **body** | [**UpdateManagementUnitsSettingsRequest**](UpdateManagementUnitsSettingsRequest)| body | |


### Return type

[**ManagementUnitAvailabilitySettingsResponse**](ManagementUnitAvailabilitySettingsResponse)


## patchWorkforcemanagementManagementunitUserTimeoffrequest



> [TimeOffRequestResponse](TimeOffRequestResponse) patchWorkforcemanagementManagementunitUserTimeoffrequest(managementUnitId, userId, timeOffRequestId, body)

Update a time off request



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}/users/{userId}/timeoffrequests/{timeOffRequestId}  

Requires ANY permissions: 

* wfm:timeOffRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let userId: String = "" // The id of the user the requested time off request belongs to
let timeOffRequestId: String = "" // The id of the time off request to update
let body: AdminTimeOffRequestPatch = new AdminTimeOffRequestPatch(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunitUserTimeoffrequest(managementUnitId: managementUnitId, userId: userId, timeOffRequestId: timeOffRequestId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunitUserTimeoffrequest was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **userId** | **String**| The id of the user the requested time off request belongs to | |
| **timeOffRequestId** | **String**| The id of the time off request to update | |
| **body** | [**AdminTimeOffRequestPatch**](AdminTimeOffRequestPatch)| body | |


### Return type

[**TimeOffRequestResponse**](TimeOffRequestResponse)


## patchWorkforcemanagementManagementunitWeekShifttrade



> [ShiftTradeResponse](ShiftTradeResponse) patchWorkforcemanagementManagementunitWeekShifttrade(managementUnitId, weekDateId, tradeId, body)

Updates a shift trade. This route can only be called by the initiating agent

Deprecated. Use new route instead (/shifttrading/trades/{tradeId}/jobs)



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}/weeks/{weekDateId}/shifttrades/{tradeId}  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let weekDateId: Date = new Date(...) // The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let tradeId: String = "" // The ID of the shift trade to update
let body: PatchShiftTradeRequest = new PatchShiftTradeRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunitWeekShifttrade(managementUnitId: managementUnitId, weekDateId: weekDateId, tradeId: tradeId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunitWeekShifttrade was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **weekDateId** | **Date**| The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **tradeId** | **String**| The ID of the shift trade to update | |
| **body** | [**PatchShiftTradeRequest**](PatchShiftTradeRequest)| body | |


### Return type

[**ShiftTradeResponse**](ShiftTradeResponse)


## patchWorkforcemanagementManagementunitWorkplan



> [WorkPlan](WorkPlan) patchWorkforcemanagementManagementunitWorkplan(managementUnitId, workPlanId, body, validationMode)

Update a work plan



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplans/{workPlanId}  

Requires ANY permissions: 

* wfm:workPlan:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let workPlanId: String = "" // The ID of the work plan to update
let body: WorkPlan = new WorkPlan(...) // body
let validationMode: WorkforceManagementAPI.ValidationMode_patchWorkforcemanagementManagementunitWorkplan = WorkforceManagementAPI.ValidationMode_patchWorkforcemanagementManagementunitWorkplan.enummember // Allows to update work plan even if validation result is invalid

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunitWorkplan(managementUnitId: managementUnitId, workPlanId: workPlanId, body: body, validationMode: validationMode) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunitWorkplan was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **workPlanId** | **String**| The ID of the work plan to update | |
| **body** | [**WorkPlan**](WorkPlan)| body | |
| **validationMode** | **String**| Allows to update work plan even if validation result is invalid | [optional]<br />**Values**: ignore ("Ignore") |


### Return type

[**WorkPlan**](WorkPlan)


## patchWorkforcemanagementManagementunitWorkplanrotation



> [WorkPlanRotationResponse](WorkPlanRotationResponse) patchWorkforcemanagementManagementunitWorkplanrotation(managementUnitId, workPlanRotationId, body)

Update a work plan rotation



Wraps PATCH /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplanrotations/{workPlanRotationId}  

Requires ANY permissions: 

* wfm:workPlanRotation:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let workPlanRotationId: String = "" // The ID of the work plan rotation to update
let body: UpdateWorkPlanRotationRequest = new UpdateWorkPlanRotationRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementManagementunitWorkplanrotation(managementUnitId: managementUnitId, workPlanRotationId: workPlanRotationId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementManagementunitWorkplanrotation was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **workPlanRotationId** | **String**| The ID of the work plan rotation to update | |
| **body** | [**UpdateWorkPlanRotationRequest**](UpdateWorkPlanRotationRequest)| body | |


### Return type

[**WorkPlanRotationResponse**](WorkPlanRotationResponse)


## patchWorkforcemanagementTimeoffrequest



> [TimeOffRequestResponse](TimeOffRequestResponse) patchWorkforcemanagementTimeoffrequest(timeOffRequestId, body)

Update a time off request for the current user



Wraps PATCH /api/v2/workforcemanagement/timeoffrequests/{timeOffRequestId}  

Requires ANY permissions: 

* wfm:agentTimeOffRequest:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let timeOffRequestId: String = "" // The ID of the time off request
let body: AgentTimeOffRequestPatch = new AgentTimeOffRequestPatch(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementTimeoffrequest(timeOffRequestId: timeOffRequestId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementTimeoffrequest was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **timeOffRequestId** | **String**| The ID of the time off request | |
| **body** | [**AgentTimeOffRequestPatch**](AgentTimeOffRequestPatch)| body | |


### Return type

[**TimeOffRequestResponse**](TimeOffRequestResponse)


## patchWorkforcemanagementTimeoffrequestsEvaluateJobStatus



> [EvaluateTimeOffJobResponse](EvaluateTimeOffJobResponse) patchWorkforcemanagementTimeoffrequestsEvaluateJobStatus(jobId, body)

Update status of time-off request evaluation job operation

This endpoint acknowledges the cancellation request, but does not wait for the job to stop. A successful response only indicates that the cancellation has been requested. The job may continue running until it reaches a cancellation point and terminates



Wraps PATCH /api/v2/workforcemanagement/timeoffrequests/evaluate/jobs/{jobId}/status  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let jobId: String = "" // The job id.
let body: UpdateEvaluateTimeOffJobStatus = new UpdateEvaluateTimeOffJobStatus(...) // The request body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementTimeoffrequestsEvaluateJobStatus(jobId: jobId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementTimeoffrequestsEvaluateJobStatus was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **jobId** | **String**| The job id. | |
| **body** | [**UpdateEvaluateTimeOffJobStatus**](UpdateEvaluateTimeOffJobStatus)| The request body | |


### Return type

[**EvaluateTimeOffJobResponse**](EvaluateTimeOffJobResponse)


## patchWorkforcemanagementUnavailabletimes



> [UnavailableTimeListing](UnavailableTimeListing) patchWorkforcemanagementUnavailabletimes(body)

Update agent unavailable times



Wraps PATCH /api/v2/workforcemanagement/unavailabletimes  

Requires ANY permissions: 

* wfm:agentUnavailableTimes:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: UpdateUnavailableTimesRequest = new UpdateUnavailableTimesRequest(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementUnavailabletimes(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementUnavailabletimes was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**UpdateUnavailableTimesRequest**](UpdateUnavailableTimesRequest)| body | |


### Return type

[**UnavailableTimeListing**](UnavailableTimeListing)


## patchWorkforcemanagementUserWorkplanbidranks



> [WorkPlanBidRanks](WorkPlanBidRanks) patchWorkforcemanagementUserWorkplanbidranks(userId, body)

Update work plan bid ranks for a user



Wraps PATCH /api/v2/workforcemanagement/users/{userId}/workplanbidranks  

Requires ANY permissions: 

* wfm:workPlanBid:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let userId: String = "" // The userId to whom the work plan bid ranks apply.
let body: WorkPlanBidRanks = new WorkPlanBidRanks(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementUserWorkplanbidranks(userId: userId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementUserWorkplanbidranks was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **userId** | **String**| The userId to whom the work plan bid ranks apply. | |
| **body** | [**WorkPlanBidRanks**](WorkPlanBidRanks)| body | |


### Return type

[**WorkPlanBidRanks**](WorkPlanBidRanks)


## patchWorkforcemanagementUsersWorkplanbidranksBulk



> [EntityListing](EntityListing) patchWorkforcemanagementUsersWorkplanbidranksBulk(body)

Update bulk work plan bid ranks on users. Max 50 users can be updated at a time.



Wraps PATCH /api/v2/workforcemanagement/users/workplanbidranks/bulk  

Requires ANY permissions: 

* wfm:workPlanBid:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: [WorkPlanBidRanks] = [new WorkPlanBidRanks(...)] // Users

// Code example
WorkforceManagementAPI.patchWorkforcemanagementUsersWorkplanbidranksBulk(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementUsersWorkplanbidranksBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**[WorkPlanBidRanks]**](WorkPlanBidRanks)| Users | |


### Return type

[**EntityListing**](EntityListing)


## patchWorkforcemanagementWorkplanbidPreferences



> [AgentWorkPlanBiddingPreferenceResponse](AgentWorkPlanBiddingPreferenceResponse) patchWorkforcemanagementWorkplanbidPreferences(bidId, body)

Update an agent&#39;s work plan bidding preference



Wraps PATCH /api/v2/workforcemanagement/workplanbids/{bidId}/preferences  

Requires ANY permissions: 

* wfm:agentWorkPlanBid:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let bidId: String = "" // The ID of the work plan bid
let body: UpdateAgentWorkPlanBiddingPreference = new UpdateAgentWorkPlanBiddingPreference(...) // body

// Code example
WorkforceManagementAPI.patchWorkforcemanagementWorkplanbidPreferences(bidId: bidId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.patchWorkforcemanagementWorkplanbidPreferences was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bidId** | **String**| The ID of the work plan bid | |
| **body** | [**UpdateAgentWorkPlanBiddingPreference**](UpdateAgentWorkPlanBiddingPreference)| body | |


### Return type

[**AgentWorkPlanBiddingPreferenceResponse**](AgentWorkPlanBiddingPreferenceResponse)


## postWorkforcemanagementAdherenceAdjustments



> [CurrentAgentAdherenceAdjustment](CurrentAgentAdherenceAdjustment) postWorkforcemanagementAdherenceAdjustments(body)

Submit an adherence adjustment for the current user



Wraps POST /api/v2/workforcemanagement/adherence/adjustments  

Requires ANY permissions: 

* wfm:agentAdherenceAdjustments:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AddAdherenceAdjustmentAgentRequest = new AddAdherenceAdjustmentAgentRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAdherenceAdjustments(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAdherenceAdjustments was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AddAdherenceAdjustmentAgentRequest**](AddAdherenceAdjustmentAgentRequest)| body | |


### Return type

[**CurrentAgentAdherenceAdjustment**](CurrentAgentAdherenceAdjustment)


## postWorkforcemanagementAdherenceAdjustmentsQuery



> [CurrentAgentCursorAdherenceAdjustmentsListing](CurrentAgentCursorAdherenceAdjustmentsListing) postWorkforcemanagementAdherenceAdjustmentsQuery(body, before, after, pageSize)

Query adherence adjustments for the current user



Wraps POST /api/v2/workforcemanagement/adherence/adjustments/query  

Requires ANY permissions: 

* wfm:agentAdherenceAdjustments:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AgentQueryAdherenceAdjustmentsRequest = new AgentQueryAdherenceAdjustmentsRequest(...) // body
let before: String = "" // The cursor that points to the start of the set of entities that has been returned.
let after: String = "" // The cursor that points to the end of the set of entities that has been returned.
let pageSize: String = "" // The page size for the listing. The maximum page size is 500.

// Code example
WorkforceManagementAPI.postWorkforcemanagementAdherenceAdjustmentsQuery(body: body, before: before, after: after, pageSize: pageSize) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAdherenceAdjustmentsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AgentQueryAdherenceAdjustmentsRequest**](AgentQueryAdherenceAdjustmentsRequest)| body | |
| **before** | **String**| The cursor that points to the start of the set of entities that has been returned. | [optional] |
| **after** | **String**| The cursor that points to the end of the set of entities that has been returned. | [optional] |
| **pageSize** | **String**| The page size for the listing. The maximum page size is 500. | [optional] |


### Return type

[**CurrentAgentCursorAdherenceAdjustmentsListing**](CurrentAgentCursorAdherenceAdjustmentsListing)


## postWorkforcemanagementAdherenceExplanations



> [AdherenceExplanationAsyncResponse](AdherenceExplanationAsyncResponse) postWorkforcemanagementAdherenceExplanations(body)

Submit an adherence explanation for the current user



Wraps POST /api/v2/workforcemanagement/adherence/explanations  

Requires ANY permissions: 

* wfm:agentAdherenceExplanation:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AddAdherenceExplanationAgentRequest = new AddAdherenceExplanationAgentRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAdherenceExplanations(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAdherenceExplanations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AddAdherenceExplanationAgentRequest**](AddAdherenceExplanationAgentRequest)| The request body | |


### Return type

[**AdherenceExplanationAsyncResponse**](AdherenceExplanationAsyncResponse)


## postWorkforcemanagementAdherenceExplanationsQuery



> [QueryAdherenceExplanationsResponse](QueryAdherenceExplanationsResponse) postWorkforcemanagementAdherenceExplanationsQuery(body, forceAsync, forceDownloadService)

Query adherence explanations for the current user



Wraps POST /api/v2/workforcemanagement/adherence/explanations/query  

Requires ANY permissions: 

* wfm:agentAdherenceExplanation:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AgentQueryAdherenceExplanationsRequest = new AgentQueryAdherenceExplanationsRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementAdherenceExplanationsQuery(body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAdherenceExplanationsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AgentQueryAdherenceExplanationsRequest**](AgentQueryAdherenceExplanationsRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**QueryAdherenceExplanationsResponse**](QueryAdherenceExplanationsResponse)


## postWorkforcemanagementAdherenceHistoricalBulk



> [WfmHistoricalAdherenceBulkResponse](WfmHistoricalAdherenceBulkResponse) postWorkforcemanagementAdherenceHistoricalBulk(body)

Request a historical adherence report in bulk



Wraps POST /api/v2/workforcemanagement/adherence/historical/bulk  

Requires ANY permissions: 

* wfm:historicalAdherence:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: WfmHistoricalAdherenceBulkQuery = new WfmHistoricalAdherenceBulkQuery(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAdherenceHistoricalBulk(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAdherenceHistoricalBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**WfmHistoricalAdherenceBulkQuery**](WfmHistoricalAdherenceBulkQuery)| body | |


### Return type

[**WfmHistoricalAdherenceBulkResponse**](WfmHistoricalAdherenceBulkResponse)


## postWorkforcemanagementAgentAdherenceAdjustments



> [AdherenceAdjustment](AdherenceAdjustment) postWorkforcemanagementAgentAdherenceAdjustments(agentId, body)

Submit an adherence adjustment on behalf of the requested agent



Wraps POST /api/v2/workforcemanagement/agents/{agentId}/adherence/adjustments  

Requires ANY permissions: 

* wfm:adherenceAdjustments:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent
let body: AddAdherenceAdjustmentAdminRequest = new AddAdherenceAdjustmentAdminRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentAdherenceAdjustments(agentId: agentId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentAdherenceAdjustments was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent | |
| **body** | [**AddAdherenceAdjustmentAdminRequest**](AddAdherenceAdjustmentAdminRequest)| body | |


### Return type

[**AdherenceAdjustment**](AdherenceAdjustment)


## postWorkforcemanagementAgentAdherenceAdjustmentsQuery



> [CursorAdherenceAdjustmentsListing](CursorAdherenceAdjustmentsListing) postWorkforcemanagementAgentAdherenceAdjustmentsQuery(agentId, body, before, after, pageSize)

Query adherence adjustments for the requested agent



Wraps POST /api/v2/workforcemanagement/agents/{agentId}/adherence/adjustments/query  

Requires ANY permissions: 

* wfm:adherenceAdjustments:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent
let body: AgentQueryAdherenceAdjustmentsRequest = new AgentQueryAdherenceAdjustmentsRequest(...) // body
let before: String = "" // The cursor that points to the start of the set of entities that has been returned.
let after: String = "" // The cursor that points to the end of the set of entities that has been returned.
let pageSize: String = "" // The page size for the listing. The maximum page size is 500.

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentAdherenceAdjustmentsQuery(agentId: agentId, body: body, before: before, after: after, pageSize: pageSize) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentAdherenceAdjustmentsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent | |
| **body** | [**AgentQueryAdherenceAdjustmentsRequest**](AgentQueryAdherenceAdjustmentsRequest)| body | |
| **before** | **String**| The cursor that points to the start of the set of entities that has been returned. | [optional] |
| **after** | **String**| The cursor that points to the end of the set of entities that has been returned. | [optional] |
| **pageSize** | **String**| The page size for the listing. The maximum page size is 500. | [optional] |


### Return type

[**CursorAdherenceAdjustmentsListing**](CursorAdherenceAdjustmentsListing)


## postWorkforcemanagementAgentAdherenceExplanations



> [AdherenceExplanationAsyncResponse](AdherenceExplanationAsyncResponse) postWorkforcemanagementAgentAdherenceExplanations(agentId, body)

Add an adherence explanation for the requested user



Wraps POST /api/v2/workforcemanagement/agents/{agentId}/adherence/explanations  

Requires ANY permissions: 

* wfm:adherenceExplanation:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent to query
let body: AddAdherenceExplanationAdminRequest = new AddAdherenceExplanationAdminRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentAdherenceExplanations(agentId: agentId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentAdherenceExplanations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent to query | |
| **body** | [**AddAdherenceExplanationAdminRequest**](AddAdherenceExplanationAdminRequest)| The request body | |


### Return type

[**AdherenceExplanationAsyncResponse**](AdherenceExplanationAsyncResponse)


## postWorkforcemanagementAgentAdherenceExplanationsQuery



> [AgentQueryAdherenceExplanationsResponse](AgentQueryAdherenceExplanationsResponse) postWorkforcemanagementAgentAdherenceExplanationsQuery(agentId, body, forceAsync, forceDownloadService)

Query adherence explanations for the given agent across a specified range



Wraps POST /api/v2/workforcemanagement/agents/{agentId}/adherence/explanations/query  

Requires ANY permissions: 

* wfm:adherenceExplanation:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent to query
let body: AgentQueryAdherenceExplanationsRequest = new AgentQueryAdherenceExplanationsRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentAdherenceExplanationsQuery(agentId: agentId, body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentAdherenceExplanationsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent to query | |
| **body** | [**AgentQueryAdherenceExplanationsRequest**](AgentQueryAdherenceExplanationsRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**AgentQueryAdherenceExplanationsResponse**](AgentQueryAdherenceExplanationsResponse)


## postWorkforcemanagementAgentUnavailabletimesQuery



> [UnavailableTimeListing](UnavailableTimeListing) postWorkforcemanagementAgentUnavailabletimesQuery(agentId, body)

Get agent unavailable times



Wraps POST /api/v2/workforcemanagement/agents/{agentId}/unavailabletimes/query  

Requires ANY permissions: 

* wfm:unavailableTimes:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent
let body: QueryAgentUnavailableTimesRequest = new QueryAgentUnavailableTimesRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentUnavailabletimesQuery(agentId: agentId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentUnavailabletimesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent | |
| **body** | [**QueryAgentUnavailableTimesRequest**](QueryAgentUnavailableTimesRequest)| body | |


### Return type

[**UnavailableTimeListing**](UnavailableTimeListing)


## postWorkforcemanagementAgents



> [MoveAgentsResponse](MoveAgentsResponse) postWorkforcemanagementAgents(body)

Move agents in and out of management unit



Wraps POST /api/v2/workforcemanagement/agents  

Requires ANY permissions: 

* wfm:agent:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: MoveAgentsRequest = new MoveAgentsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgents(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgents was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**MoveAgentsRequest**](MoveAgentsRequest)| body | |


### Return type

[**MoveAgentsResponse**](MoveAgentsResponse)


## postWorkforcemanagementAgentsIntegrationsHrisQuery



> [AgentsIntegrationsListing](AgentsIntegrationsListing) postWorkforcemanagementAgentsIntegrationsHrisQuery(body)

Query integrations for agents



Wraps POST /api/v2/workforcemanagement/agents/integrations/hris/query  

Requires ANY permissions: 

* wfm:agent:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: QueryAgentsIntegrationsRequest = new QueryAgentsIntegrationsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentsIntegrationsHrisQuery(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentsIntegrationsHrisQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**QueryAgentsIntegrationsRequest**](QueryAgentsIntegrationsRequest)| body | |


### Return type

[**AgentsIntegrationsListing**](AgentsIntegrationsListing)


## postWorkforcemanagementAgentsMeAdherenceHistoricalJobs



> [WfmAgentHistoricalAdherenceResponse](WfmAgentHistoricalAdherenceResponse) postWorkforcemanagementAgentsMeAdherenceHistoricalJobs(expand, body)

Request an agent historical adherence report

The maximum supported range for historical adherence queries is 31 days, or 7 days when the expand query parameter includes any of the following: exceptionInfo, actuals, scheduledActivities



Wraps POST /api/v2/workforcemanagement/agents/me/adherence/historical/jobs  

Requires ANY permissions: 

* wfm:agentHistoricalAdherence:view
* wfm:agentHistoricalAdherenceConformance:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let expand: [String] = [""] // Which fields, if any, to expand with. wfm:AgentHistoricalAdherenceConformance:view permission is required for conformance, and wfm:agentSchedule:view permission is required for scheduledActivities.
let body: WfmHistoricalAdherenceQueryForAgent = new WfmHistoricalAdherenceQueryForAgent(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentsMeAdherenceHistoricalJobs(expand: expand, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentsMeAdherenceHistoricalJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **expand** | [**[String]**](String)| Which fields, if any, to expand with. wfm:AgentHistoricalAdherenceConformance:view permission is required for conformance, and wfm:agentSchedule:view permission is required for scheduledActivities. | [optional]<br />**Values**: exceptioninfo ("exceptionInfo"), actuals ("actuals"), scheduledactivities ("scheduledActivities"), conformance ("conformance") |
| **body** | [**WfmHistoricalAdherenceQueryForAgent**](WfmHistoricalAdherenceQueryForAgent)| body | [optional] |


### Return type

[**WfmAgentHistoricalAdherenceResponse**](WfmAgentHistoricalAdherenceResponse)


## postWorkforcemanagementAgentsMePossibleworkshifts



> [AgentPossibleWorkShiftsResponse](AgentPossibleWorkShiftsResponse) postWorkforcemanagementAgentsMePossibleworkshifts(body)

Get agent possible work shifts for requested time frame



Wraps POST /api/v2/workforcemanagement/agents/me/possibleworkshifts  

Requires ANY permissions: 

* wfm:agentPossibleWorkShifts:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AgentPossibleWorkShiftsRequest = new AgentPossibleWorkShiftsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentsMePossibleworkshifts(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentsMePossibleworkshifts was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AgentPossibleWorkShiftsRequest**](AgentPossibleWorkShiftsRequest)| body | |


### Return type

[**AgentPossibleWorkShiftsResponse**](AgentPossibleWorkShiftsResponse)


## postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkAdd



> [AgentBulkAddOpportunityEnrollmentsResponse](AgentBulkAddOpportunityEnrollmentsResponse) postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkAdd(body)

Bulk add enrollments to opportunities for the authenticated agent

Allows an agent to enroll in opportunities. This endpoint can return partial success.



Wraps POST /api/v2/workforcemanagement/agents/opportunities/enrollments/bulk/add  

Requires ANY permissions: 

* wfm:agentOpportunitiesEnrollments:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AgentBulkAddOpportunityEnrollmentsRequest = new AgentBulkAddOpportunityEnrollmentsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkAdd(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkAdd was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AgentBulkAddOpportunityEnrollmentsRequest**](AgentBulkAddOpportunityEnrollmentsRequest)| body | |


### Return type

[**AgentBulkAddOpportunityEnrollmentsResponse**](AgentBulkAddOpportunityEnrollmentsResponse)


## postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkStatusesUpdate



> [AgentBulkStatusUpdateOpportunityEnrollmentsResponse](AgentBulkStatusUpdateOpportunityEnrollmentsResponse) postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkStatusesUpdate(body)

Bulk update enrollment status for the authenticated agent

Allows an agent to update the status of their enrollments (e.g. withdraw). Returns partial success if some enrollments cannot be updated.



Wraps POST /api/v2/workforcemanagement/agents/opportunities/enrollments/bulk/statuses/update  

Requires ANY permissions: 

* wfm:agentOpportunitiesEnrollmentsStatuses:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AgentBulkStatusUpdateOpportunityEnrollmentsRequest = new AgentBulkStatusUpdateOpportunityEnrollmentsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkStatusesUpdate(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentsOpportunitiesEnrollmentsBulkStatusesUpdate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AgentBulkStatusUpdateOpportunityEnrollmentsRequest**](AgentBulkStatusUpdateOpportunityEnrollmentsRequest)| body | |


### Return type

[**AgentBulkStatusUpdateOpportunityEnrollmentsResponse**](AgentBulkStatusUpdateOpportunityEnrollmentsResponse)


## postWorkforcemanagementAgentsOpportunitiesQuery



> [AgentQueryOpportunitiesResponse](AgentQueryOpportunitiesResponse) postWorkforcemanagementAgentsOpportunitiesQuery(body, expand, forceDownloadService)

Query opportunities for the authenticated agent

Queries within the specified date range. Each opportunity includes the agent&#39;s enrollment details if they have enrolled.



Wraps POST /api/v2/workforcemanagement/agents/opportunities/query  

Requires ANY permissions: 

* wfm:agentOpportunitiesQuery:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: QueryOpportunitiesRequest = new QueryOpportunitiesRequest(...) // body
let expand: WorkforceManagementAPI.Expand_postWorkforcemanagementAgentsOpportunitiesQuery = WorkforceManagementAPI.Expand_postWorkforcemanagementAgentsOpportunitiesQuery.enummember // List of resources to expand
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentsOpportunitiesQuery(body: body, expand: expand, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentsOpportunitiesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**QueryOpportunitiesRequest**](QueryOpportunitiesRequest)| body | |
| **expand** | **String**| List of resources to expand | [optional]<br />**Values**: enrollment ("enrollment") |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**AgentQueryOpportunitiesResponse**](AgentQueryOpportunitiesResponse)


## postWorkforcemanagementAgentschedulesManagementunitsMine



> [AgentMuQueryResponse](AgentMuQueryResponse) postWorkforcemanagementAgentschedulesManagementunitsMine(body, forceAsync, forceDownloadService)

Fetch agent schedules for the logged in user&#39;s management unit



Wraps POST /api/v2/workforcemanagement/agentschedules/managementunits/mine  

Requires ANY permissions: 

* wfm:agentManagementUnitSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AgentMuScheduleQuery = new AgentMuScheduleQuery(...) // body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentschedulesManagementunitsMine(body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentschedulesManagementunitsMine was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AgentMuScheduleQuery**](AgentMuScheduleQuery)| body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**AgentMuQueryResponse**](AgentMuQueryResponse)


## postWorkforcemanagementAgentschedulesMine



> [BuCurrentAgentScheduleSearchResponse](BuCurrentAgentScheduleSearchResponse) postWorkforcemanagementAgentschedulesMine(body, expand)

Get published schedule for the current user



Wraps POST /api/v2/workforcemanagement/agentschedules/mine  

Requires ANY permissions: 

* wfm:agentSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: BuGetCurrentAgentScheduleRequest = new BuGetCurrentAgentScheduleRequest(...) // body
let expand: [String] = [""] // Include to access additional data on the agent schedules

// Code example
WorkforceManagementAPI.postWorkforcemanagementAgentschedulesMine(body: body, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAgentschedulesMine was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**BuGetCurrentAgentScheduleRequest**](BuGetCurrentAgentScheduleRequest)| body | |
| **expand** | [**[String]**](String)| Include to access additional data on the agent schedules | [optional]<br />**Values**: agentschedulesWorkplansperweek ("agentSchedules.workPlansPerWeek") |


### Return type

[**BuCurrentAgentScheduleSearchResponse**](BuCurrentAgentScheduleSearchResponse)


## postWorkforcemanagementAlternativeshiftsOffersJobs



> [AlternativeShiftAsyncResponse](AlternativeShiftAsyncResponse) postWorkforcemanagementAlternativeshiftsOffersJobs(body)

Request a list of alternative shift offers for a given schedule



Wraps POST /api/v2/workforcemanagement/alternativeshifts/offers/jobs  

Requires ANY permissions: 

* wfm:agentAlternativeShift:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AlternativeShiftOffersRequest = new AlternativeShiftOffersRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAlternativeshiftsOffersJobs(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAlternativeshiftsOffersJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AlternativeShiftOffersRequest**](AlternativeShiftOffersRequest)| The request body | |


### Return type

[**AlternativeShiftAsyncResponse**](AlternativeShiftAsyncResponse)


## postWorkforcemanagementAlternativeshiftsOffersSearchJobs



> [AlternativeShiftAsyncResponse](AlternativeShiftAsyncResponse) postWorkforcemanagementAlternativeshiftsOffersSearchJobs(body)

Request a search of alternative shift offers for a given shift



Wraps POST /api/v2/workforcemanagement/alternativeshifts/offers/search/jobs  

Requires ANY permissions: 

* wfm:agentAlternativeShift:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AlternativeShiftSearchOffersRequest = new AlternativeShiftSearchOffersRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAlternativeshiftsOffersSearchJobs(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAlternativeshiftsOffersSearchJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AlternativeShiftSearchOffersRequest**](AlternativeShiftSearchOffersRequest)| The request body | |


### Return type

[**AlternativeShiftAsyncResponse**](AlternativeShiftAsyncResponse)


## postWorkforcemanagementAlternativeshiftsTrades



> [AlternativeShiftTradeResponse](AlternativeShiftTradeResponse) postWorkforcemanagementAlternativeshiftsTrades(body)

Create my alternative shift trade using an existing offer&#39;s jobId



Wraps POST /api/v2/workforcemanagement/alternativeshifts/trades  

Requires ANY permissions: 

* wfm:agentAlternativeShift:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: CreateAlternativeShiftTradeRequest = new CreateAlternativeShiftTradeRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementAlternativeshiftsTrades(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementAlternativeshiftsTrades was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**CreateAlternativeShiftTradeRequest**](CreateAlternativeShiftTradeRequest)| The request body | |


### Return type

[**AlternativeShiftTradeResponse**](AlternativeShiftTradeResponse)


## postWorkforcemanagementBusinessunitActivitycodes



> [BusinessUnitActivityCode](BusinessUnitActivityCode) postWorkforcemanagementBusinessunitActivitycodes(businessUnitId, body)

Create a new activity code



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/activitycodes  

Requires ANY permissions: 

* wfm:activityCode:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit, or 'mine' for the business unit of the logged-in user.
let body: CreateActivityCodeRequest = new CreateActivityCodeRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivitycodes(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivitycodes was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit, or 'mine' for the business unit of the logged-in user. | |
| **body** | [**CreateActivityCodeRequest**](CreateActivityCodeRequest)| body | |


### Return type

[**BusinessUnitActivityCode**](BusinessUnitActivityCode)


## postWorkforcemanagementBusinessunitActivityplanDeletionsJobs



> [ActivityPlanJobResponse](ActivityPlanJobResponse) postWorkforcemanagementBusinessunitActivityplanDeletionsJobs(businessUnitId, activityPlanId)

Delete an activity plan

Triggers a job to delete the activity plan. No further changes to the activity plan can be made



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/deletions/jobs  

Requires ANY permissions: 

* wfm:activityPlanDeletionJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan to delete

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanDeletionsJobs(businessUnitId: businessUnitId, activityPlanId: activityPlanId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanDeletionsJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan to delete | |


### Return type

[**ActivityPlanJobResponse**](ActivityPlanJobResponse)


## postWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJobs



> [ActivityPlanJobResponse](ActivityPlanJobResponse) postWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJobs(businessUnitId, activityPlanId, occurrenceId)

Delete an occurrence for the activity plan

Triggers a job to delete an occurrence of the activity plan. The activity plan cannot be updated until the job completes



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/occurrences/{occurrenceId}/deletions/jobs  

Requires ANY permissions: 

* wfm:activityPlanOccurrenceDeletionJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan
let occurrenceId: String = "" // The ID of the activity plan occurrence

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJobs(businessUnitId: businessUnitId, activityPlanId: activityPlanId, occurrenceId: occurrenceId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanOccurrenceDeletionsJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan | |
| **occurrenceId** | **String**| The ID of the activity plan occurrence | |


### Return type

[**ActivityPlanJobResponse**](ActivityPlanJobResponse)


## postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJobs



> [ActivityPlanJobResponse](ActivityPlanJobResponse) postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJobs(businessUnitId, activityPlanId, occurrenceId, sessionId, body)

Triggers a job to delete users from a session in the activity plan occurrence



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/occurrences/{occurrenceId}/sessions/{sessionId}/users/deletions/jobs  

Requires ANY permissions: 

* wfm:activityPlanOccurrenceSessionUserDeletionJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan
let occurrenceId: String = "" // The ID of the activity plan occurrence
let sessionId: String = "" // The ID of the activity plan occurrence session
let body: ActivityPlanDeletionSessionUserIds = new ActivityPlanDeletionSessionUserIds(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJobs(businessUnitId: businessUnitId, activityPlanId: activityPlanId, occurrenceId: occurrenceId, sessionId: sessionId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionUsersDeletionsJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan | |
| **occurrenceId** | **String**| The ID of the activity plan occurrence | |
| **sessionId** | **String**| The ID of the activity plan occurrence session | |
| **body** | [**ActivityPlanDeletionSessionUserIds**](ActivityPlanDeletionSessionUserIds)| body | |


### Return type

[**ActivityPlanJobResponse**](ActivityPlanJobResponse)


## postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJobs



> [ActivityPlanJobResponse](ActivityPlanJobResponse) postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJobs(businessUnitId, activityPlanId, occurrenceId, body)

Triggers a job to delete sessions for the activity plan occurrence



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/occurrences/{occurrenceId}/sessions/deletions/jobs  

Requires ANY permissions: 

* wfm:activityPlanOccurrenceSessionDeletionJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan
let occurrenceId: String = "" // The ID of the activity plan occurrence
let body: ActivityPlanDeletionSessionIds = new ActivityPlanDeletionSessionIds(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJobs(businessUnitId: businessUnitId, activityPlanId: activityPlanId, occurrenceId: occurrenceId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanOccurrenceSessionsDeletionsJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan | |
| **occurrenceId** | **String**| The ID of the activity plan occurrence | |
| **body** | [**ActivityPlanDeletionSessionIds**](ActivityPlanDeletionSessionIds)| body | |


### Return type

[**ActivityPlanJobResponse**](ActivityPlanJobResponse)


## postWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJobs



> [ActivityPlanOccurrencesDeletionJobResponse](ActivityPlanOccurrencesDeletionJobResponse) postWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJobs(businessUnitId, activityPlanId, body)

Delete occurrences for the activity plan

Triggers a job to delete occurrences of the activity plan. The activity plan cannot be updated until the job completes



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/occurrences/deletions/jobs  

Requires ANY permissions: 

* wfm:activityPlanOccurrenceDeletionJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan
let body: ActivityPlanDeletionOccurrenceIds = new ActivityPlanDeletionOccurrenceIds(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJobs(businessUnitId: businessUnitId, activityPlanId: activityPlanId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanOccurrencesDeletionsJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan | |
| **body** | [**ActivityPlanDeletionOccurrenceIds**](ActivityPlanDeletionOccurrenceIds)| body | |


### Return type

[**ActivityPlanOccurrencesDeletionJobResponse**](ActivityPlanOccurrencesDeletionJobResponse)


## postWorkforcemanagementBusinessunitActivityplanRunsJobs



> [ActivityPlanRunJobResponse](ActivityPlanRunJobResponse) postWorkforcemanagementBusinessunitActivityplanRunsJobs(businessUnitId, activityPlanId)

Run an activity plan manually

Triggers a job running the activity plan. The activity plan cannot be updated until the job completes



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans/{activityPlanId}/runs/jobs  

Requires ANY permissions: 

* wfm:activityPlanRunJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let activityPlanId: String = "" // The ID of the activity plan to run

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanRunsJobs(businessUnitId: businessUnitId, activityPlanId: activityPlanId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplanRunsJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **activityPlanId** | **String**| The ID of the activity plan to run | |


### Return type

[**ActivityPlanRunJobResponse**](ActivityPlanRunJobResponse)


## postWorkforcemanagementBusinessunitActivityplans



> [ActivityPlanResponse](ActivityPlanResponse) postWorkforcemanagementBusinessunitActivityplans(businessUnitId, body)

Create an activity plan



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/activityplans  

Requires ANY permissions: 

* wfm:activityPlan:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: CreateActivityPlanRequest = new CreateActivityPlanRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplans(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitActivityplans was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**CreateActivityPlanRequest**](CreateActivityPlanRequest)| body | |


### Return type

[**ActivityPlanResponse**](ActivityPlanResponse)


## postWorkforcemanagementBusinessunitAdherenceAdjustmentsQuery



> [CursorAdherenceAdjustmentsListing](CursorAdherenceAdjustmentsListing) postWorkforcemanagementBusinessunitAdherenceAdjustmentsQuery(businessUnitId, body, before, after, pageSize)

Query adherence adjustments for a business unit. Results will be returned using cursor pagination



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/query  

Requires ANY permissions: 

* wfm:adherenceAdjustments:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BuQueryAdherenceAdjustmentsRequest = new BuQueryAdherenceAdjustmentsRequest(...) // body
let before: String = "" // The cursor that points to the start of the set of entities that has been returned.
let after: String = "" // The cursor that points to the end of the set of entities that has been returned.
let pageSize: String = "" // The page size for the listing. The maximum page size is 500.

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitAdherenceAdjustmentsQuery(businessUnitId: businessUnitId, body: body, before: before, after: after, pageSize: pageSize) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitAdherenceAdjustmentsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BuQueryAdherenceAdjustmentsRequest**](BuQueryAdherenceAdjustmentsRequest)| body | |
| **before** | **String**| The cursor that points to the start of the set of entities that has been returned. | [optional] |
| **after** | **String**| The cursor that points to the end of the set of entities that has been returned. | [optional] |
| **pageSize** | **String**| The page size for the listing. The maximum page size is 500. | [optional] |


### Return type

[**CursorAdherenceAdjustmentsListing**](CursorAdherenceAdjustmentsListing)


## postWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs



> [BuAdherenceAdjustmentsQueryJob](BuAdherenceAdjustmentsQueryJob) postWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs(businessUnitId, body)

Creates an async query job for adherence adjustments in a business unit.



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/query/jobs  

Requires ANY permissions: 

* wfm:adherenceAdjustments:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BuQueryAdherenceAdjustmentsRequest = new BuQueryAdherenceAdjustmentsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitAdherenceAdjustmentsQueryJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BuQueryAdherenceAdjustmentsRequest**](BuQueryAdherenceAdjustmentsRequest)| body | |


### Return type

[**BuAdherenceAdjustmentsQueryJob**](BuAdherenceAdjustmentsQueryJob)


## postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes



> [AdherenceAdjustmentsReasonCode](AdherenceAdjustmentsReasonCode) postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes(businessUnitId, body)

Create an adherence adjustment reason code for a business unit



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/reasoncodes  

Requires ANY permissions: 

* wfm:adherenceAdjustmentsReasonCodes:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: CreateAdherenceAdjustmentsReasonCodeRequest = new CreateAdherenceAdjustmentsReasonCodeRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodes was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**CreateAdherenceAdjustmentsReasonCodeRequest**](CreateAdherenceAdjustmentsReasonCodeRequest)| body | |


### Return type

[**AdherenceAdjustmentsReasonCode**](AdherenceAdjustmentsReasonCode)


## postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk



> [AdherenceAdjustmentsReasonCodesListing](AdherenceAdjustmentsReasonCodesListing) postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk(businessUnitId, body)

Create adherence adjustment reason codes in bulk for a business unit



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/adjustments/reasoncodes/bulk  

Requires ANY permissions: 

* wfm:adherenceAdjustmentsReasonCodes:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: CreateAdherenceAdjustmentsReasonCodesBulkRequest = new CreateAdherenceAdjustmentsReasonCodesBulkRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitAdherenceAdjustmentsReasoncodesBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**CreateAdherenceAdjustmentsReasonCodesBulkRequest**](CreateAdherenceAdjustmentsReasonCodesBulkRequest)| body | |


### Return type

[**AdherenceAdjustmentsReasonCodesListing**](AdherenceAdjustmentsReasonCodesListing)


## postWorkforcemanagementBusinessunitAdherenceExplanationsQuery



> [BuQueryAdherenceExplanationsResponse](BuQueryAdherenceExplanationsResponse) postWorkforcemanagementBusinessunitAdherenceExplanationsQuery(businessUnitId, body, forceAsync, forceDownloadService)

Query adherence explanations across an entire business unit for the requested period



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/adherence/explanations/query  

Requires ANY permissions: 

* wfm:adherenceExplanation:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BuQueryAdherenceExplanationsRequest = new BuQueryAdherenceExplanationsRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitAdherenceExplanationsQuery(businessUnitId: businessUnitId, body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitAdherenceExplanationsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BuQueryAdherenceExplanationsRequest**](BuQueryAdherenceExplanationsRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**BuQueryAdherenceExplanationsResponse**](BuQueryAdherenceExplanationsResponse)


## postWorkforcemanagementBusinessunitAgentschedulesSearch



> [BuAsyncAgentSchedulesSearchResponse](BuAsyncAgentSchedulesSearchResponse) postWorkforcemanagementBusinessunitAgentschedulesSearch(businessUnitId, body, forceAsync, forceDownloadService)

Search published schedules



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/agentschedules/search  

Requires ANY permissions: 

* wfm:schedule:view
* wfm:publishedSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BuSearchAgentSchedulesRequest = new BuSearchAgentSchedulesRequest(...) // body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitAgentschedulesSearch(businessUnitId: businessUnitId, body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitAgentschedulesSearch was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BuSearchAgentSchedulesRequest**](BuSearchAgentSchedulesRequest)| body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**BuAsyncAgentSchedulesSearchResponse**](BuAsyncAgentSchedulesSearchResponse)


## postWorkforcemanagementBusinessunitAlternativeshiftsTradesSearch



> [BuListAlternativeShiftTradesResponse](BuListAlternativeShiftTradesResponse) postWorkforcemanagementBusinessunitAlternativeshiftsTradesSearch(businessUnitId, body, forceAsync)

List alternative shifts trades for a given management unit or agent



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/alternativeshifts/trades/search  

Requires ANY permissions: 

* wfm:alternativeShift:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: SearchAlternativeShiftTradesRequest = new SearchAlternativeShiftTradesRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitAlternativeshiftsTradesSearch(businessUnitId: businessUnitId, body: body, forceAsync: forceAsync) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitAlternativeshiftsTradesSearch was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**SearchAlternativeShiftTradesRequest**](SearchAlternativeShiftTradesRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes | [optional] |


### Return type

[**BuListAlternativeShiftTradesResponse**](BuListAlternativeShiftTradesResponse)


## postWorkforcemanagementBusinessunitCapacityplanCopy



> [CapacityPlanResponse](CapacityPlanResponse) postWorkforcemanagementBusinessunitCapacityplanCopy(businessUnitId, capacityPlanId, body)

Copy a capacity plan



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/{capacityPlanId}/copy  

Requires ANY permissions: 

* wfm:capacityPlan:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let capacityPlanId: String = "" // The ID of the capacity plan
let body: CopyCapacityPlanRequest = new CopyCapacityPlanRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplanCopy(businessUnitId: businessUnitId, capacityPlanId: capacityPlanId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplanCopy was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **capacityPlanId** | **String**| The ID of the capacity plan | |
| **body** | [**CopyCapacityPlanRequest**](CopyCapacityPlanRequest)| body | |


### Return type

[**CapacityPlanResponse**](CapacityPlanResponse)


## postWorkforcemanagementBusinessunitCapacityplanRequirementGenerate



> [CapacityPlanStaffingRequirementResult](CapacityPlanStaffingRequirementResult) postWorkforcemanagementBusinessunitCapacityplanRequirementGenerate(businessUnitId, capacityPlanId)

Regenerate requirements for capacity plan



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/{capacityPlanId}/requirement/generate  

Requires ANY permissions: 

* wfm:capacityPlan:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let capacityPlanId: String = "" // The ID of the capacity plan

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplanRequirementGenerate(businessUnitId: businessUnitId, capacityPlanId: capacityPlanId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplanRequirementGenerate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **capacityPlanId** | **String**| The ID of the capacity plan | |


### Return type

[**CapacityPlanStaffingRequirementResult**](CapacityPlanStaffingRequirementResult)


## postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations



> [CapacityPlanStaffingGroupMetricChangeResponse](CapacityPlanStaffingGroupMetricChangeResponse) postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations(businessUnitId, capacityPlanId, body)

Create staffing group allocations for a capacity plan



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/{capacityPlanId}/staffinggroupallocations  

Requires ANY permissions: 

* wfm:capacityPlan:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let capacityPlanId: String = "" // The ID of the capacity plan
let body: CreateCapacityPlanStaffingGroupMetricChangeRequest = new CreateCapacityPlanStaffingGroupMetricChangeRequest(...) // 

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations(businessUnitId: businessUnitId, capacityPlanId: capacityPlanId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **capacityPlanId** | **String**| The ID of the capacity plan | |
| **body** | [**CreateCapacityPlanStaffingGroupMetricChangeRequest**](CreateCapacityPlanStaffingGroupMetricChangeRequest)|  | |


### Return type

[**CapacityPlanStaffingGroupMetricChangeResponse**](CapacityPlanStaffingGroupMetricChangeResponse)


## postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistoryQuery



> [CapacityPlanStaffingGroupMetricChangeHistoryListResponse](CapacityPlanStaffingGroupMetricChangeHistoryListResponse) postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistoryQuery(businessUnitId, capacityPlanId, body)

Query staffing groups allocations history for a capacity plan



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/{capacityPlanId}/staffinggroupallocationshistory/query  

Requires ANY permissions: 

* wfm:capacityPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let capacityPlanId: String = "" // The ID of the capacity plan
let body: QueryCapacityPlanStaffingGroupMetricChangeHistory = new QueryCapacityPlanStaffingGroupMetricChangeHistory(...) // 

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistoryQuery(businessUnitId: businessUnitId, capacityPlanId: capacityPlanId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplanStaffinggroupallocationshistoryQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **capacityPlanId** | **String**| The ID of the capacity plan | |
| **body** | [**QueryCapacityPlanStaffingGroupMetricChangeHistory**](QueryCapacityPlanStaffingGroupMetricChangeHistory)|  | |


### Return type

[**CapacityPlanStaffingGroupMetricChangeHistoryListResponse**](CapacityPlanStaffingGroupMetricChangeHistoryListResponse)


## postWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecastForceregenerate



> [LongTermRequirementsResponse](LongTermRequirementsResponse) postWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecastForceregenerate(businessUnitId, weekDateId, forecastId)

Force regenerate the latest long term staffing requirements for a business unit



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplanning/longtermrequirements/automaticbestmethod/weeks/{weekDateId}/forecasts/{forecastId}/forceregenerate  

Requires ANY permissions: 

* wfm:longTermStaffing:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // 
let weekDateId: Date = new Date(...) // weekDateId of forecast, format yyyy-MM-dd. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let forecastId: String = "" // forecastId of forecast

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecastForceregenerate(businessUnitId: businessUnitId, weekDateId: weekDateId, forecastId: forecastId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplanningLongtermrequirementsAutomaticbestmethodWeekForecastForceregenerate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**|  | |
| **weekDateId** | **Date**| weekDateId of forecast, format yyyy-MM-dd. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **forecastId** | **String**| forecastId of forecast | |


### Return type

[**LongTermRequirementsResponse**](LongTermRequirementsResponse)


## postWorkforcemanagementBusinessunitCapacityplans



> [CapacityPlanResponse](CapacityPlanResponse) postWorkforcemanagementBusinessunitCapacityplans(businessUnitId, body)

Create a new capacity plan



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans  

Requires ANY permissions: 

* wfm:capacityPlan:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: CapacityPlanRequest = new CapacityPlanRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplans(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplans was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**CapacityPlanRequest**](CapacityPlanRequest)| body | |


### Return type

[**CapacityPlanResponse**](CapacityPlanResponse)


## postWorkforcemanagementBusinessunitCapacityplansBulkRemove



> Void postWorkforcemanagementBusinessunitCapacityplansBulkRemove(businessUnitId, body)

Delete capacity plans in a business unit



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/bulk/remove  

Requires ANY permissions: 

* wfm:capacityPlan:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: CapacityPlanDeleteRequest = new CapacityPlanDeleteRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplansBulkRemove(businessUnitId: businessUnitId, body: body) { (error) in
    if let error = error {
        dump(error)
    } else {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplansBulkRemove was successful")
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**CapacityPlanDeleteRequest**](CapacityPlanDeleteRequest)| body | |


### Return type

`nil` (empty response body)


## postWorkforcemanagementBusinessunitCapacityplansForecastUploadurls



> [CapacityPlanForecastImportUploadResponse](CapacityPlanForecastImportUploadResponse) postWorkforcemanagementBusinessunitCapacityplansForecastUploadurls(businessUnitId, body)

Creates signed upload URLs for importing hourly and daily forecasts for a capacity plan

Returns two upload URLs, one for the hourly forecast and one for the daily forecast. Once both uploads are complete, call POST /capacityplans (new capacity plan) or PATCH /capacityplans/{capacityPlanId} (existing capacity plan) or POST /capacityplans/{capacityPlanId}/copy (copy capacity plan) with both upload keys in importedForecast



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/capacityplans/forecast/uploadurls  

Requires ANY permissions: 

* wfm:capacityPlanForecast:upload

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: CapacityPlanForecastImportUploadRequest = new CapacityPlanForecastImportUploadRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplansForecastUploadurls(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitCapacityplansForecastUploadurls was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**CapacityPlanForecastImportUploadRequest**](CapacityPlanForecastImportUploadRequest)| body | |


### Return type

[**CapacityPlanForecastImportUploadResponse**](CapacityPlanForecastImportUploadResponse)


## postWorkforcemanagementBusinessunitDecisionmetricsUpdate



> [DecisionMetricsUpdateJobResponse](DecisionMetricsUpdateJobResponse) postWorkforcemanagementBusinessunitDecisionmetricsUpdate(businessUnitId, body)

Initiates the decision metrics update process



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/decisionmetrics/update  

Requires ANY permissions: 

* wfm:decisionMetrics:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: DecisionMetricsUpdateJobRequest = new DecisionMetricsUpdateJobRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitDecisionmetricsUpdate(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitDecisionmetricsUpdate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**DecisionMetricsUpdateJobRequest**](DecisionMetricsUpdateJobRequest)| body | |


### Return type

[**DecisionMetricsUpdateJobResponse**](DecisionMetricsUpdateJobResponse)


## postWorkforcemanagementBusinessunitDecisionmetricsUpdateUploadurl



> [DecisionMetricsUploadResponse](DecisionMetricsUploadResponse) postWorkforcemanagementBusinessunitDecisionmetricsUpdateUploadurl(businessUnitId, body)

Creates a signed upload URL for updating decision metrics



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/decisionmetrics/update/uploadurl  

Requires ANY permissions: 

* wfm:decisionMetrics:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: UploadUrlRequestBody = new UploadUrlRequestBody(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitDecisionmetricsUpdateUploadurl(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitDecisionmetricsUpdateUploadurl was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**UploadUrlRequestBody**](UploadUrlRequestBody)| body | |


### Return type

[**DecisionMetricsUploadResponse**](DecisionMetricsUploadResponse)


## postWorkforcemanagementBusinessunitIntraday



> [AsyncIntradayResponse](AsyncIntradayResponse) postWorkforcemanagementBusinessunitIntraday(businessUnitId, body, forceAsync)

Get intraday data for the given date for the requested planningGroupIds



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/intraday  

Requires ANY permissions: 

* wfm:intraday:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: IntradayPlanningGroupRequest = new IntradayPlanningGroupRequest(...) // body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitIntraday(businessUnitId: businessUnitId, body: body, forceAsync: forceAsync) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitIntraday was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**IntradayPlanningGroupRequest**](IntradayPlanningGroupRequest)| body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes | [optional] |


### Return type

[**AsyncIntradayResponse**](AsyncIntradayResponse)


## postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJobs



> [AggregatedSessionExportJobResponse](AggregatedSessionExportJobResponse) postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJobs(businessUnitId, body)

Create a session export job



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/mainforecast/continuousforecast/session/export/forecast/jobs  

Requires ALL permissions: 

* wfm:mainForecastExportForecast:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: AggregatedExportJobRequest = new AggregatedExportJobRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJobs(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportForecastJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**AggregatedExportJobRequest**](AggregatedExportJobRequest)| The request body | |


### Return type

[**AggregatedSessionExportJobResponse**](AggregatedSessionExportJobResponse)


## postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJobs



> [AggregatedHistoricalExportJobResponse](AggregatedHistoricalExportJobResponse) postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJobs(businessUnitId, body)

Create a historical export job



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/mainforecast/continuousforecast/session/export/historical/jobs  

Requires ALL permissions: 

* wfm:mainForecastExportHistorical:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: AggregatedExportJobRequest = new AggregatedExportJobRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJobs(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportHistoricalJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**AggregatedExportJobRequest**](AggregatedExportJobRequest)| The request body | |


### Return type

[**AggregatedHistoricalExportJobResponse**](AggregatedHistoricalExportJobResponse)


## postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJobs



> [AggregatedSnapshotExportJobResponse](AggregatedSnapshotExportJobResponse) postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJobs(businessUnitId, body)

Create a snapshot export job



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/mainforecast/continuousforecast/session/export/snapshot/jobs  

Requires ALL permissions: 

* wfm:mainForecastExportSnapshot:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: AggregatedExportSnapshotJobRequest = new AggregatedExportSnapshotJobRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJobs(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitMainforecastContinuousforecastSessionExportSnapshotJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**AggregatedExportSnapshotJobRequest**](AggregatedExportSnapshotJobRequest)| The request body | |


### Return type

[**AggregatedSnapshotExportJobResponse**](AggregatedSnapshotExportJobResponse)


## postWorkforcemanagementBusinessunitOpportunitiesBulkAdd



> [BulkAddOpportunitiesResponse](BulkAddOpportunitiesResponse) postWorkforcemanagementBusinessunitOpportunitiesBulkAdd(businessUnitId, body)

Bulk add opportunities



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/opportunities/bulk/add  

Requires ANY permissions: 

* wfm:opportunities:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BulkAddOpportunitiesRequest = new BulkAddOpportunitiesRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesBulkAdd(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesBulkAdd was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BulkAddOpportunitiesRequest**](BulkAddOpportunitiesRequest)| body | |


### Return type

[**BulkAddOpportunitiesResponse**](BulkAddOpportunitiesResponse)


## postWorkforcemanagementBusinessunitOpportunitiesBulkPublish



> [BulkPublishOpportunitiesResponse](BulkPublishOpportunitiesResponse) postWorkforcemanagementBusinessunitOpportunitiesBulkPublish(businessUnitId, body)

Bulk publish opportunities

Published opportunities become available for agent enrollment when they open. Returns partial success if some opportunities cannot be published.



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/opportunities/bulk/publish  

Requires ANY permissions: 

* wfm:opportunities:publish

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BulkOpportunitiesRequest = new BulkOpportunitiesRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesBulkPublish(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesBulkPublish was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BulkOpportunitiesRequest**](BulkOpportunitiesRequest)| body | |


### Return type

[**BulkPublishOpportunitiesResponse**](BulkPublishOpportunitiesResponse)


## postWorkforcemanagementBusinessunitOpportunitiesBulkRemove



> [BulkRemoveOpportunitiesResponse](BulkRemoveOpportunitiesResponse) postWorkforcemanagementBusinessunitOpportunitiesBulkRemove(businessUnitId, body)

Bulk remove opportunities

This operation is permanent and cannot be undone. Returns partial success if some opportunities cannot be removed.



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/opportunities/bulk/remove  

Requires ANY permissions: 

* wfm:opportunities:delete

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BulkOpportunitiesRequest = new BulkOpportunitiesRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesBulkRemove(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesBulkRemove was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BulkOpportunitiesRequest**](BulkOpportunitiesRequest)| body | |


### Return type

[**BulkRemoveOpportunitiesResponse**](BulkRemoveOpportunitiesResponse)


## postWorkforcemanagementBusinessunitOpportunitiesBulkStatusesUpdate



> [BulkOpportunitiesStatusUpdateResponse](BulkOpportunitiesStatusUpdateResponse) postWorkforcemanagementBusinessunitOpportunitiesBulkStatusesUpdate(businessUnitId, body)

Bulk update opportunities status

If status is Closed, pending enrollments are automatically denied; approved enrollments remain in schedules. Returns partial success if some opportunities cannot be updated.



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/opportunities/bulk/statuses/update  

Requires ANY permissions: 

* wfm:opportunitiesStatuses:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BulkOpportunitiesStatusUpdateRequest = new BulkOpportunitiesStatusUpdateRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesBulkStatusesUpdate(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesBulkStatusesUpdate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BulkOpportunitiesStatusUpdateRequest**](BulkOpportunitiesStatusUpdateRequest)| body | |


### Return type

[**BulkOpportunitiesStatusUpdateResponse**](BulkOpportunitiesStatusUpdateResponse)


## postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsBulkStatusesUpdate



> [BulkUpdateOpportunityEnrollmentsStatusResponse](BulkUpdateOpportunityEnrollmentsStatusResponse) postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsBulkStatusesUpdate(businessUnitId, body)

Bulk update enrollment status

Updates the status of enrollments (approve/deny). Returns partial success if some enrollments cannot be updated.



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/opportunities/enrollments/bulk/statuses/update  

Requires ANY permissions: 

* wfm:opportunitiesEnrollmentsStatuses:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BulkOpportunityEnrollmentsStatusUpdateRequest = new BulkOpportunityEnrollmentsStatusUpdateRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsBulkStatusesUpdate(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsBulkStatusesUpdate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BulkOpportunityEnrollmentsStatusUpdateRequest**](BulkOpportunityEnrollmentsStatusUpdateRequest)| body | |


### Return type

[**BulkUpdateOpportunityEnrollmentsStatusResponse**](BulkUpdateOpportunityEnrollmentsStatusResponse)


## postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsQuery



> [QueryOpportunityEnrollmentsResponse](QueryOpportunityEnrollmentsResponse) postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsQuery(businessUnitId, body, expand, forceDownloadService)

Query enrollments

For more information about opportunities, use the expand parameter.



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/opportunities/enrollments/query  

Requires ANY permissions: 

* wfm:opportunitiesEnrollmentsQuery:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: QueryOpportunityEnrollmentsRequest = new QueryOpportunityEnrollmentsRequest(...) // body
let expand: WorkforceManagementAPI.Expand_postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsQuery = WorkforceManagementAPI.Expand_postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsQuery.enummember // List of resources to expand
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsQuery(businessUnitId: businessUnitId, body: body, expand: expand, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesEnrollmentsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**QueryOpportunityEnrollmentsRequest**](QueryOpportunityEnrollmentsRequest)| body | |
| **expand** | **String**| List of resources to expand | [optional]<br />**Values**: opportunities ("opportunities") |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**QueryOpportunityEnrollmentsResponse**](QueryOpportunityEnrollmentsResponse)


## postWorkforcemanagementBusinessunitOpportunitiesExternalactivitiesQuery



> [QueryExternalActivityOpportunitiesResponse](QueryExternalActivityOpportunitiesResponse) postWorkforcemanagementBusinessunitOpportunitiesExternalactivitiesQuery(businessUnitId, body)

Query opportunities by external activity IDs



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/opportunities/externalactivities/query  

Requires ANY permissions: 

* wfm:opportunitiesExternalActivitiesQuery:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BulkOpportunitiesExternalActivitiesRequest = new BulkOpportunitiesExternalActivitiesRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesExternalactivitiesQuery(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesExternalactivitiesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BulkOpportunitiesExternalActivitiesRequest**](BulkOpportunitiesExternalActivitiesRequest)| body | |


### Return type

[**QueryExternalActivityOpportunitiesResponse**](QueryExternalActivityOpportunitiesResponse)


## postWorkforcemanagementBusinessunitOpportunitiesQuery



> [QueryOpportunitiesResponse](QueryOpportunitiesResponse) postWorkforcemanagementBusinessunitOpportunitiesQuery(businessUnitId, body, forceDownloadService)

Query opportunities within the specified date range



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/opportunities/query  

Requires ANY permissions: 

* wfm:opportunitiesQuery:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: QueryOpportunitiesRequest = new QueryOpportunitiesRequest(...) // body
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesQuery(businessUnitId: businessUnitId, body: body, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitOpportunitiesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**QueryOpportunitiesRequest**](QueryOpportunitiesRequest)| body | |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**QueryOpportunitiesResponse**](QueryOpportunitiesResponse)


## postWorkforcemanagementBusinessunitPlanninggroups



> [PlanningGroup](PlanningGroup) postWorkforcemanagementBusinessunitPlanninggroups(businessUnitId, body)

Adds a new planning group

If the request body contains queue references in route paths, routing:queue:view is required in each referenced queue&#39;s division.



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/planninggroups  

Requires ALL permissions: 

* wfm:planningGroup:add
* routing:queue:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit.
let body: CreatePlanningGroupRequest = new CreatePlanningGroupRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitPlanninggroups(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitPlanninggroups was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit. | |
| **body** | [**CreatePlanningGroupRequest**](CreatePlanningGroupRequest)| body | |


### Return type

[**PlanningGroup**](PlanningGroup)


## postWorkforcemanagementBusinessunitSchedulebidCopy



> [ScheduleBid](ScheduleBid) postWorkforcemanagementBusinessunitSchedulebidCopy(businessUnitId, bidId, body)

Copy a schedule bid



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/{bidId}/copy  

Requires ANY permissions: 

* wfm:scheduleBid:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the schedule bid to copy
let body: CopyScheduleBid = new CopyScheduleBid(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitSchedulebidCopy(businessUnitId: businessUnitId, bidId: bidId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitSchedulebidCopy was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the schedule bid to copy | |
| **body** | [**CopyScheduleBid**](CopyScheduleBid)| body | |


### Return type

[**ScheduleBid**](ScheduleBid)


## postWorkforcemanagementBusinessunitSchedulebidGroups



> [ScheduleBidGroupResponse](ScheduleBidGroupResponse) postWorkforcemanagementBusinessunitSchedulebidGroups(businessUnitId, bidId, body)

Add a bid group in a given schedule bid



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/{bidId}/groups  

Requires ANY permissions: 

* wfm:scheduleBidGroup:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the schedule bid associated with the bid groups
let body: ScheduleBidGroupCreate = new ScheduleBidGroupCreate(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitSchedulebidGroups(businessUnitId: businessUnitId, bidId: bidId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitSchedulebidGroups was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the schedule bid associated with the bid groups | |
| **body** | [**ScheduleBidGroupCreate**](ScheduleBidGroupCreate)| body | |


### Return type

[**ScheduleBidGroupResponse**](ScheduleBidGroupResponse)


## postWorkforcemanagementBusinessunitSchedulebids



> [ScheduleBid](ScheduleBid) postWorkforcemanagementBusinessunitSchedulebids(businessUnitId, body)

Create a new schedule bid



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids  

Requires ANY permissions: 

* wfm:scheduleBid:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: CreateScheduleBid = new CreateScheduleBid(...) // The schedule bid to be created

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitSchedulebids(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitSchedulebids was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**CreateScheduleBid**](CreateScheduleBid)| The schedule bid to be created | |


### Return type

[**ScheduleBid**](ScheduleBid)


## postWorkforcemanagementBusinessunitSchedulebidsEffectiveschedulesets



> [AgentsEffectiveScheduleSetResponse](AgentsEffectiveScheduleSetResponse) postWorkforcemanagementBusinessunitSchedulebidsEffectiveschedulesets(businessUnitId, body)

Fetch all the agents with effective schedule set for the given BU



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/schedulebids/effectiveschedulesets  

Requires ANY permissions: 

* wfm:scheduleBid:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: QueryEffectiveScheduleSetsRequest = new QueryEffectiveScheduleSetsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitSchedulebidsEffectiveschedulesets(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitSchedulebidsEffectiveschedulesets was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**QueryEffectiveScheduleSetsRequest**](QueryEffectiveScheduleSetsRequest)| body | |


### Return type

[**AgentsEffectiveScheduleSetResponse**](AgentsEffectiveScheduleSetResponse)


## postWorkforcemanagementBusinessunitServicegoaltemplates



> [ServiceGoalTemplate](ServiceGoalTemplate) postWorkforcemanagementBusinessunitServicegoaltemplates(businessUnitId, body)

Adds a new service goal template



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/servicegoaltemplates  

Requires ANY permissions: 

* wfm:serviceGoalTemplate:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit.
let body: CreateServiceGoalTemplate = new CreateServiceGoalTemplate(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitServicegoaltemplates(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitServicegoaltemplates was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit. | |
| **body** | [**CreateServiceGoalTemplate**](CreateServiceGoalTemplate)| body | |


### Return type

[**ServiceGoalTemplate**](ServiceGoalTemplate)


## postWorkforcemanagementBusinessunitShifttradingTradesEvaluateJobs



> [ShiftTradeEvaluateTradesBuJobResponse](ShiftTradeEvaluateTradesBuJobResponse) postWorkforcemanagementBusinessunitShifttradingTradesEvaluateJobs(businessUnitId, body, forceAsync, forceDownloadService)

Queries and evaluates against shift trade configuration shift trades in a management unit per week



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/shifttrading/trades/evaluate/jobs  

Requires ANY permissions: 

* wfm:shiftTradeRequest:view
* wfm:shiftTradeRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: EvaluateShiftTradeListJobRequest = new EvaluateShiftTradeListJobRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitShifttradingTradesEvaluateJobs(businessUnitId: businessUnitId, body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitShifttradingTradesEvaluateJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**EvaluateShiftTradeListJobRequest**](EvaluateShiftTradeListJobRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**ShiftTradeEvaluateTradesBuJobResponse**](ShiftTradeEvaluateTradesBuJobResponse)


## postWorkforcemanagementBusinessunitShifttradingTradesQueryJobs



> [ShiftTradeQueryTradesBuJobResponse](ShiftTradeQueryTradesBuJobResponse) postWorkforcemanagementBusinessunitShifttradingTradesQueryJobs(businessUnitId, body, forceAsync, forceDownloadService)

Queries shift trades in a management unit per user



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/shifttrading/trades/query/jobs  

Requires ANY permissions: 

* wfm:shiftTradeRequest:view
* wfm:shiftTradeRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: QueryShiftTradeListJobRequest = new QueryShiftTradeListJobRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitShifttradingTradesQueryJobs(businessUnitId: businessUnitId, body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitShifttradingTradesQueryJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**QueryShiftTradeListJobRequest**](QueryShiftTradeListJobRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**ShiftTradeQueryTradesBuJobResponse**](ShiftTradeQueryTradesBuJobResponse)


## postWorkforcemanagementBusinessunitShifttradingTradesStateBulkJobs



> [ShiftTradeBulkUpdateTradeStateBuJobResponse](ShiftTradeBulkUpdateTradeStateBuJobResponse) postWorkforcemanagementBusinessunitShifttradingTradesStateBulkJobs(businessUnitId, body, forceAsync, forceDownloadService)

Bulk update multiple trade states. Permits a supervisor to approve or deny multiple trades.



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/shifttrading/trades/state/bulk/jobs  

Requires ANY permissions: 

* wfm:shiftTradeRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BulkUpdateShiftTradeListJobRequest = new BulkUpdateShiftTradeListJobRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitShifttradingTradesStateBulkJobs(businessUnitId: businessUnitId, body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitShifttradingTradesStateBulkJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BulkUpdateShiftTradeListJobRequest**](BulkUpdateShiftTradeListJobRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**ShiftTradeBulkUpdateTradeStateBuJobResponse**](ShiftTradeBulkUpdateTradeStateBuJobResponse)


## postWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJobs



> [ShiftTradeSearchUnmatchedTradesBuJobResponse](ShiftTradeSearchUnmatchedTradesBuJobResponse) postWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJobs(businessUnitId, body, forceAsync, forceDownloadService)

Start an async job to find potential shift trade matches for the current receiving user



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/shifttrading/unmatched/search/jobs  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: SearchUnmatchedShiftTradeListJobRequest = new SearchUnmatchedShiftTradeListJobRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJobs(businessUnitId: businessUnitId, body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitShifttradingUnmatchedSearchJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**SearchUnmatchedShiftTradeListJobRequest**](SearchUnmatchedShiftTradeListJobRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**ShiftTradeSearchUnmatchedTradesBuJobResponse**](ShiftTradeSearchUnmatchedTradesBuJobResponse)


## postWorkforcemanagementBusinessunitShifttradingWeeksSummaryJobs



> [ShiftTradeQueryWeekSummariesBuJobResponse](ShiftTradeQueryWeekSummariesBuJobResponse) postWorkforcemanagementBusinessunitShifttradingWeeksSummaryJobs(businessUnitId, body, forceAsync)

Retrieves the summary of shift trades in a matched state per week



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/shifttrading/weeks/summary/jobs  

Requires ANY permissions: 

* wfm:shiftTradeRequest:view
* wfm:shiftTradeRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: QueryWeekSummaryListJobRequest = new QueryWeekSummaryListJobRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitShifttradingWeeksSummaryJobs(businessUnitId: businessUnitId, body: body, forceAsync: forceAsync) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitShifttradingWeeksSummaryJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**QueryWeekSummaryListJobRequest**](QueryWeekSummaryListJobRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |


### Return type

[**ShiftTradeQueryWeekSummariesBuJobResponse**](ShiftTradeQueryWeekSummariesBuJobResponse)


## postWorkforcemanagementBusinessunitStaffinggroups



> [StaffingGroupResponse](StaffingGroupResponse) postWorkforcemanagementBusinessunitStaffinggroups(businessUnitId, body)

Creates a new staffing group



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/staffinggroups  

Requires ANY permissions: 

* wfm:staffingGroup:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: CreateStaffingGroupRequest = new CreateStaffingGroupRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitStaffinggroups(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitStaffinggroups was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**CreateStaffingGroupRequest**](CreateStaffingGroupRequest)| body | |


### Return type

[**StaffingGroupResponse**](StaffingGroupResponse)


## postWorkforcemanagementBusinessunitStaffinggroupsPlanninggroupsQuery



> [PlanningGroupToStaffingGroupsListing](PlanningGroupToStaffingGroupsListing) postWorkforcemanagementBusinessunitStaffinggroupsPlanninggroupsQuery(businessUnitId, body)

Gets a list of planning group to staffing groups list association



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/staffinggroups/planninggroups/query  

Requires ANY permissions: 

* wfm:staffingGroup:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: QueryPlanningGroupToStaffingGroupsRequest = new QueryPlanningGroupToStaffingGroupsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitStaffinggroupsPlanninggroupsQuery(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitStaffinggroupsPlanninggroupsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**QueryPlanningGroupToStaffingGroupsRequest**](QueryPlanningGroupToStaffingGroupsRequest)| body | |


### Return type

[**PlanningGroupToStaffingGroupsListing**](PlanningGroupToStaffingGroupsListing)


## postWorkforcemanagementBusinessunitStaffinggroupsQuery



> [UserStaffingGroupListing](UserStaffingGroupListing) postWorkforcemanagementBusinessunitStaffinggroupsQuery(businessUnitId, body, forceDownloadService)

Gets staffing group associations for a list of user IDs



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/staffinggroups/query  

Requires ANY permissions: 

* wfm:staffingGroup:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: QueryUserStaffingGroupListRequest = new QueryUserStaffingGroupListRequest(...) // body
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitStaffinggroupsQuery(businessUnitId: businessUnitId, body: body, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitStaffinggroupsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**QueryUserStaffingGroupListRequest**](QueryUserStaffingGroupListRequest)| body | |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service | [optional] |


### Return type

[**UserStaffingGroupListing**](UserStaffingGroupListing)


## postWorkforcemanagementBusinessunitTimeofflimitGranularityconversion



> [BuConvertTimeOffLimitGranularityJobResponse](BuConvertTimeOffLimitGranularityJobResponse) postWorkforcemanagementBusinessunitTimeofflimitGranularityconversion(businessUnitId, timeOffLimitId, body)

Converts existing time-off limit to another granularity.



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/granularityconversion  

Requires ANY permissions: 

* wfm:timeOffLimit:convertGranularity

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffLimitId: String = "" // The ID of the time-off limit
let body: BuConvertTimeOffLimitGranularityJobRequest = new BuConvertTimeOffLimitGranularityJobRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimitGranularityconversion(businessUnitId: businessUnitId, timeOffLimitId: timeOffLimitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimitGranularityconversion was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffLimitId** | **String**| The ID of the time-off limit | |
| **body** | [**BuConvertTimeOffLimitGranularityJobRequest**](BuConvertTimeOffLimitGranularityJobRequest)| body | |


### Return type

[**BuConvertTimeOffLimitGranularityJobResponse**](BuConvertTimeOffLimitGranularityJobResponse)


## postWorkforcemanagementBusinessunitTimeofflimitValuesImport



> [BuTimeOffLimitResponse](BuTimeOffLimitResponse) postWorkforcemanagementBusinessunitTimeofflimitValuesImport(businessUnitId, timeOffLimitId, body)

Starts importing the uploaded time-off limit values

Call after uploading the time-off limit values data to the url supplied by the /import/uploadurl route



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/values/import  

Requires ANY permissions: 

* wfm:timeOffLimit:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffLimitId: String = "" // The ID of the time-off limit object to set limit values for
let body: BuImportTimeOffLimitValuesRequest = new BuImportTimeOffLimitValuesRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimitValuesImport(businessUnitId: businessUnitId, timeOffLimitId: timeOffLimitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimitValuesImport was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffLimitId** | **String**| The ID of the time-off limit object to set limit values for | |
| **body** | [**BuImportTimeOffLimitValuesRequest**](BuImportTimeOffLimitValuesRequest)| body | |


### Return type

[**BuTimeOffLimitResponse**](BuTimeOffLimitResponse)


## postWorkforcemanagementBusinessunitTimeofflimitValuesImportUploadurl



> [BuImportTimeOffLimitValuesUploadResponse](BuImportTimeOffLimitValuesUploadResponse) postWorkforcemanagementBusinessunitTimeofflimitValuesImportUploadurl(businessUnitId, timeOffLimitId, body)

Creates a signed upload URL for importing values into time-off limit

Once the upload is complete, call the /import route to start the import process



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/values/import/uploadurl  

Requires ANY permissions: 

* wfm:timeOffLimit:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffLimitId: String = "" // The ID of the time-off limit object to set values for
let body: BuTimeOffLimitValuesImportUploadUrlRequest = new BuTimeOffLimitValuesImportUploadUrlRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimitValuesImportUploadurl(businessUnitId: businessUnitId, timeOffLimitId: timeOffLimitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimitValuesImportUploadurl was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffLimitId** | **String**| The ID of the time-off limit object to set values for | |
| **body** | [**BuTimeOffLimitValuesImportUploadUrlRequest**](BuTimeOffLimitValuesImportUploadUrlRequest)| body | |


### Return type

[**BuImportTimeOffLimitValuesUploadResponse**](BuImportTimeOffLimitValuesUploadResponse)


## postWorkforcemanagementBusinessunitTimeofflimitValuesQuery



> [BuTimeOffLimitValuesForGranularityResponse](BuTimeOffLimitValuesForGranularityResponse) postWorkforcemanagementBusinessunitTimeofflimitValuesQuery(businessUnitId, timeOffLimitId, body)

Retrieves time-off limit related values based on a given set of filters.



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/values/query  

Requires ANY permissions: 

* wfm:timeOffLimit:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffLimitId: String = "" // The ID of the time-off limit
let body: QueryTimeOffLimitValuesForGranularityRequest = new QueryTimeOffLimitValuesForGranularityRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimitValuesQuery(businessUnitId: businessUnitId, timeOffLimitId: timeOffLimitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimitValuesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffLimitId** | **String**| The ID of the time-off limit | |
| **body** | [**QueryTimeOffLimitValuesForGranularityRequest**](QueryTimeOffLimitValuesForGranularityRequest)| body | |


### Return type

[**BuTimeOffLimitValuesForGranularityResponse**](BuTimeOffLimitValuesForGranularityResponse)


## postWorkforcemanagementBusinessunitTimeofflimits



> [BuTimeOffLimitResponse](BuTimeOffLimitResponse) postWorkforcemanagementBusinessunitTimeofflimits(businessUnitId, body)

Creates a new time-off limit object



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits  

Requires ANY permissions: 

* wfm:timeOffLimit:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BuCreateTimeOffLimitRequest = new BuCreateTimeOffLimitRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimits(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimits was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BuCreateTimeOffLimitRequest**](BuCreateTimeOffLimitRequest)| body | |


### Return type

[**BuTimeOffLimitResponse**](BuTimeOffLimitResponse)


## postWorkforcemanagementBusinessunitTimeofflimitsValuesQuery



> [BuTimeOffLimitValuesResponse](BuTimeOffLimitValuesResponse) postWorkforcemanagementBusinessunitTimeofflimitsValuesQuery(businessUnitId, body)

Retrieves time-off limit related values based on a given set of filters. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/values/query instead



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/values/query  

Requires ANY permissions: 

* wfm:timeOffLimit:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: QueryTimeOffLimitValuesRequest = new QueryTimeOffLimitValuesRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimitsValuesQuery(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeofflimitsValuesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**QueryTimeOffLimitValuesRequest**](QueryTimeOffLimitValuesRequest)| body | |


### Return type

[**BuTimeOffLimitValuesResponse**](BuTimeOffLimitValuesResponse)


## postWorkforcemanagementBusinessunitTimeoffplans



> [BuTimeOffPlanResponse](BuTimeOffPlanResponse) postWorkforcemanagementBusinessunitTimeoffplans(businessUnitId, body)

Creates a new time-off plan



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans  

Requires ANY permissions: 

* wfm:timeOffPlan:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: BuCreateTimeOffPlanRequest = new BuCreateTimeOffPlanRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeoffplans(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitTimeoffplans was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**BuCreateTimeOffPlanRequest**](BuCreateTimeOffPlanRequest)| body | |


### Return type

[**BuTimeOffPlanResponse**](BuTimeOffPlanResponse)


## postWorkforcemanagementBusinessunitUnavailabletimesSchedulesQuery



> [QueryAgentScheduleUnavailableTimesResponse](QueryAgentScheduleUnavailableTimesResponse) postWorkforcemanagementBusinessunitUnavailabletimesSchedulesQuery(businessUnitId, body)

Get agent schedule generation unavailable times



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/unavailabletimes/schedules/query  

Requires ANY permissions: 

* wfm:unavailableTimes:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: QueryAgentScheduleUnavailableTimesRequest = new QueryAgentScheduleUnavailableTimesRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitUnavailabletimesSchedulesQuery(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitUnavailabletimesSchedulesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**QueryAgentScheduleUnavailableTimesRequest**](QueryAgentScheduleUnavailableTimesRequest)| body | |


### Return type

[**QueryAgentScheduleUnavailableTimesResponse**](QueryAgentScheduleUnavailableTimesResponse)


## postWorkforcemanagementBusinessunitUnavailabletimesSettingsQuery



> [QueryAvailabilityManagementUnitsSettingsResponse](QueryAvailabilityManagementUnitsSettingsResponse) postWorkforcemanagementBusinessunitUnavailabletimesSettingsQuery(businessUnitId, body)

Query availability management units settings



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/unavailabletimes/settings/query  

Requires ANY permissions: 

* wfm:managementUnit:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: QueryAvailabilityManagementUnitsSettingsRequest = new QueryAvailabilityManagementUnitsSettingsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitUnavailabletimesSettingsQuery(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitUnavailabletimesSettingsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**QueryAvailabilityManagementUnitsSettingsRequest**](QueryAvailabilityManagementUnitsSettingsRequest)| body | |


### Return type

[**QueryAvailabilityManagementUnitsSettingsResponse**](QueryAvailabilityManagementUnitsSettingsResponse)


## postWorkforcemanagementBusinessunitWeekScheduleAgentschedulesQuery



> [BuAsyncAgentSchedulesQueryResponse](BuAsyncAgentSchedulesQueryResponse) postWorkforcemanagementBusinessunitWeekScheduleAgentschedulesQuery(businessUnitId, weekId, scheduleId, body, forceAsync, forceDownloadService)

Loads agent schedule data from the schedule. Used in combination with the metadata route



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/agentschedules/query  

Requires ANY permissions: 

* wfm:schedule:view
* wfm:publishedSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let scheduleId: String = "" // The ID of the schedule
let body: BuQueryAgentSchedulesRequest = new BuQueryAgentSchedulesRequest(...) // body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekScheduleAgentschedulesQuery(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId, body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekScheduleAgentschedulesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **scheduleId** | **String**| The ID of the schedule | |
| **body** | [**BuQueryAgentSchedulesRequest**](BuQueryAgentSchedulesRequest)| body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**BuAsyncAgentSchedulesQueryResponse**](BuAsyncAgentSchedulesQueryResponse)


## postWorkforcemanagementBusinessunitWeekScheduleCopy



> [BuAsyncScheduleResponse](BuAsyncScheduleResponse) postWorkforcemanagementBusinessunitWeekScheduleCopy(businessUnitId, weekId, scheduleId, body)

Copy a schedule



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/copy  

Requires ANY permissions: 

* wfm:schedule:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let scheduleId: String = "" // The ID of the schedule to copy
let body: BuCopyScheduleRequest = new BuCopyScheduleRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekScheduleCopy(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekScheduleCopy was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **scheduleId** | **String**| The ID of the schedule to copy | |
| **body** | [**BuCopyScheduleRequest**](BuCopyScheduleRequest)| body | |


### Return type

[**BuAsyncScheduleResponse**](BuAsyncScheduleResponse)


## postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculations



> [PerformancePredictionRecalculationResponse](PerformancePredictionRecalculationResponse) postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculations(businessUnitId, weekId, scheduleId, body)

Request a daily recalculation of the performance prediction for the associated schedule



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/performancepredictions/recalculations  

Requires ANY permissions: 

* wfm:schedule:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the performance prediction belongs
let weekId: String = "" // First day of schedule week in yyyy-MM-dd format
let scheduleId: String = "" // The ID of the schedule the performance prediction belongs to
let body: WfmProcessUploadRequest = new WfmProcessUploadRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculations(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the performance prediction belongs | |
| **weekId** | **String**| First day of schedule week in yyyy-MM-dd format | |
| **scheduleId** | **String**| The ID of the schedule the performance prediction belongs to | |
| **body** | [**WfmProcessUploadRequest**](WfmProcessUploadRequest)| body | |


### Return type

[**PerformancePredictionRecalculationResponse**](PerformancePredictionRecalculationResponse)


## postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculationsUploadurl



> [PerformancePredictionRecalculationUploadResponse](PerformancePredictionRecalculationUploadResponse) postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculationsUploadurl(businessUnitId, weekId, scheduleId, body)

Upload daily activity changes to be able to request a performance prediction recalculation



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/performancepredictions/recalculations/uploadurl  

Requires ANY permissions: 

* wfm:schedule:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the performance prediction belongs
let weekId: String = "" // First day of schedule week in yyyy-MM-dd format
let scheduleId: String = "" // The ID of the schedule the performance prediction belongs to
let body: UploadUrlRequestBody = new UploadUrlRequestBody(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculationsUploadurl(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedulePerformancepredictionsRecalculationsUploadurl was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the performance prediction belongs | |
| **weekId** | **String**| First day of schedule week in yyyy-MM-dd format | |
| **scheduleId** | **String**| The ID of the schedule the performance prediction belongs to | |
| **body** | [**UploadUrlRequestBody**](UploadUrlRequestBody)| body | |


### Return type

[**PerformancePredictionRecalculationUploadResponse**](PerformancePredictionRecalculationUploadResponse)


## postWorkforcemanagementBusinessunitWeekScheduleReschedule



> [BuAsyncScheduleRunResponse](BuAsyncScheduleRunResponse) postWorkforcemanagementBusinessunitWeekScheduleReschedule(businessUnitId, weekId, scheduleId, body)

Start a rescheduling run



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/reschedule  

Requires ANY permissions: 

* wfm:schedule:generate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let scheduleId: String = "" // The ID of the schedule
let body: BuRescheduleRequest = new BuRescheduleRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekScheduleReschedule(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekScheduleReschedule was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **scheduleId** | **String**| The ID of the schedule | |
| **body** | [**BuRescheduleRequest**](BuRescheduleRequest)| body | |


### Return type

[**BuAsyncScheduleRunResponse**](BuAsyncScheduleRunResponse)


## postWorkforcemanagementBusinessunitWeekScheduleUpdate



> [BuAsyncScheduleResponse](BuAsyncScheduleResponse) postWorkforcemanagementBusinessunitWeekScheduleUpdate(businessUnitId, weekId, scheduleId, body)

Starts processing a schedule update

Call after uploading the schedule data to the url supplied by the /update/uploadurl route



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/update  

Requires ANY permissions: 

* wfm:schedule:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let scheduleId: String = "" // The ID of the schedule
let body: ProcessScheduleUpdateUploadRequest = new ProcessScheduleUpdateUploadRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekScheduleUpdate(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekScheduleUpdate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **scheduleId** | **String**| The ID of the schedule | |
| **body** | [**ProcessScheduleUpdateUploadRequest**](ProcessScheduleUpdateUploadRequest)| body | |


### Return type

[**BuAsyncScheduleResponse**](BuAsyncScheduleResponse)


## postWorkforcemanagementBusinessunitWeekScheduleUpdateUploadurl



> [UpdateScheduleUploadResponse](UpdateScheduleUploadResponse) postWorkforcemanagementBusinessunitWeekScheduleUpdateUploadurl(businessUnitId, weekId, scheduleId, body)

Creates a signed upload URL for updating a schedule

Once the upload is complete, call the /{scheduleId}/update route to start the schedule update process



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/{scheduleId}/update/uploadurl  

Requires ANY permissions: 

* wfm:schedule:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let scheduleId: String = "" // The ID of the schedule
let body: UploadUrlRequestBody = new UploadUrlRequestBody(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekScheduleUpdateUploadurl(businessUnitId: businessUnitId, weekId: weekId, scheduleId: scheduleId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekScheduleUpdateUploadurl was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **scheduleId** | **String**| The ID of the schedule | |
| **body** | [**UploadUrlRequestBody**](UploadUrlRequestBody)| body | |


### Return type

[**UpdateScheduleUploadResponse**](UpdateScheduleUploadResponse)


## postWorkforcemanagementBusinessunitWeekSchedules



> [BuScheduleMetadata](BuScheduleMetadata) postWorkforcemanagementBusinessunitWeekSchedules(businessUnitId, weekId, body)

Create a blank schedule



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules  

Requires ANY permissions: 

* wfm:schedule:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let body: BuCreateBlankScheduleRequest = new BuCreateBlankScheduleRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedules(businessUnitId: businessUnitId, weekId: weekId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedules was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **body** | [**BuCreateBlankScheduleRequest**](BuCreateBlankScheduleRequest)| body | |


### Return type

[**BuScheduleMetadata**](BuScheduleMetadata)


## postWorkforcemanagementBusinessunitWeekSchedulesGenerate



> [BuAsyncScheduleRunResponse](BuAsyncScheduleRunResponse) postWorkforcemanagementBusinessunitWeekSchedulesGenerate(businessUnitId, weekId, body)

Generate a schedule



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/generate  

Requires ANY permissions: 

* wfm:schedule:generate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let body: BuGenerateScheduleRequest = new BuGenerateScheduleRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedulesGenerate(businessUnitId: businessUnitId, weekId: weekId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedulesGenerate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **body** | [**BuGenerateScheduleRequest**](BuGenerateScheduleRequest)| body | |


### Return type

[**BuAsyncScheduleRunResponse**](BuAsyncScheduleRunResponse)


## postWorkforcemanagementBusinessunitWeekSchedulesImport



> [ScheduleUploadProcessingResponse](ScheduleUploadProcessingResponse) postWorkforcemanagementBusinessunitWeekSchedulesImport(businessUnitId, weekId, body)

Starts processing a schedule import

Call after uploading the schedule data to the url supplied by the /import/uploadurl route



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/import  

Requires ANY permissions: 

* wfm:schedule:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let body: WfmProcessUploadRequest = new WfmProcessUploadRequest(...) // 

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedulesImport(businessUnitId: businessUnitId, weekId: weekId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedulesImport was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **body** | [**WfmProcessUploadRequest**](WfmProcessUploadRequest)|  | |


### Return type

[**ScheduleUploadProcessingResponse**](ScheduleUploadProcessingResponse)


## postWorkforcemanagementBusinessunitWeekSchedulesImportUploadurl



> [ImportScheduleUploadResponse](ImportScheduleUploadResponse) postWorkforcemanagementBusinessunitWeekSchedulesImportUploadurl(businessUnitId, weekId, body)

Creates a signed upload URL for importing a schedule

Once the upload is complete, call the /import route to start the schedule import process



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekId}/schedules/import/uploadurl  

Requires ANY permissions: 

* wfm:schedule:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let weekId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let body: UploadUrlRequestBody = new UploadUrlRequestBody(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedulesImportUploadurl(businessUnitId: businessUnitId, weekId: weekId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekSchedulesImportUploadurl was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **weekId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **body** | [**UploadUrlRequestBody**](UploadUrlRequestBody)| body | |


### Return type

[**ImportScheduleUploadResponse**](ImportScheduleUploadResponse)


## postWorkforcemanagementBusinessunitWeekShorttermforecastCopy



> [AsyncForecastOperationResult](AsyncForecastOperationResult) postWorkforcemanagementBusinessunitWeekShorttermforecastCopy(businessUnitId, weekDateId, forecastId, body, forceAsync)

Copy a short term forecast



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts/{forecastId}/copy  

Requires ANY permissions: 

* wfm:shortTermForecast:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: Date = new Date(...) // The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let forecastId: String = "" // The ID of the forecast to copy
let body: CopyBuForecastRequest = new CopyBuForecastRequest(...) // body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekShorttermforecastCopy(businessUnitId: businessUnitId, weekDateId: weekDateId, forecastId: forecastId, body: body, forceAsync: forceAsync) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekShorttermforecastCopy was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **Date**| The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **forecastId** | **String**| The ID of the forecast to copy | |
| **body** | [**CopyBuForecastRequest**](CopyBuForecastRequest)| body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes | [optional] |


### Return type

[**AsyncForecastOperationResult**](AsyncForecastOperationResult)


## postWorkforcemanagementBusinessunitWeekShorttermforecastsGenerate



> [AsyncForecastOperationResult](AsyncForecastOperationResult) postWorkforcemanagementBusinessunitWeekShorttermforecastsGenerate(businessUnitId, weekDateId, body, forceAsync)

Generate a short term forecast



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts/generate  

Requires ANY permissions: 

* wfm:shortTermForecast:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: Date = new Date(...) // The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let body: GenerateBuForecastRequest = new GenerateBuForecastRequest(...) // body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekShorttermforecastsGenerate(businessUnitId: businessUnitId, weekDateId: weekDateId, body: body, forceAsync: forceAsync) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekShorttermforecastsGenerate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **Date**| The week start date of the forecast in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **body** | [**GenerateBuForecastRequest**](GenerateBuForecastRequest)| body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes | [optional] |


### Return type

[**AsyncForecastOperationResult**](AsyncForecastOperationResult)


## postWorkforcemanagementBusinessunitWeekShorttermforecastsImport



> [ImportForecastResponse](ImportForecastResponse) postWorkforcemanagementBusinessunitWeekShorttermforecastsImport(businessUnitId, weekDateId, body)

Starts importing the uploaded short term forecast

Call after uploading the forecast data to the url supplied by the /import/uploadurl route



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts/import  

Requires ANY permissions: 

* wfm:shortTermForecast:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let body: WfmProcessUploadRequest = new WfmProcessUploadRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekShorttermforecastsImport(businessUnitId: businessUnitId, weekDateId: weekDateId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekShorttermforecastsImport was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **body** | [**WfmProcessUploadRequest**](WfmProcessUploadRequest)| body | |


### Return type

[**ImportForecastResponse**](ImportForecastResponse)


## postWorkforcemanagementBusinessunitWeekShorttermforecastsImportUploadurl



> [ImportForecastUploadResponse](ImportForecastUploadResponse) postWorkforcemanagementBusinessunitWeekShorttermforecastsImportUploadurl(businessUnitId, weekDateId, body)

Creates a signed upload URL for importing a short term forecast

Once the upload is complete, call the /import route to start the short term forecast import process



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/weeks/{weekDateId}/shorttermforecasts/import/uploadurl  

Requires ANY permissions: 

* wfm:shortTermForecast:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit to which the forecast belongs
let weekDateId: Date = new Date(...) // First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let body: UploadUrlRequestBody = new UploadUrlRequestBody(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekShorttermforecastsImportUploadurl(businessUnitId: businessUnitId, weekDateId: weekDateId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWeekShorttermforecastsImportUploadurl was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit to which the forecast belongs | |
| **weekDateId** | **Date**| First day of schedule week in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **body** | [**UploadUrlRequestBody**](UploadUrlRequestBody)| body | |


### Return type

[**ImportForecastUploadResponse**](ImportForecastUploadResponse)


## postWorkforcemanagementBusinessunitWorkplanbidCopy



> [WorkPlanBid](WorkPlanBid) postWorkforcemanagementBusinessunitWorkplanbidCopy(businessUnitId, bidId, body)

Copy a work plan bid



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids/{bidId}/copy  

Requires ANY permissions: 

* wfm:workPlanBid:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The ID of the work plan bid to copy
let body: CopyWorkPlanBid = new CopyWorkPlanBid(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWorkplanbidCopy(businessUnitId: businessUnitId, bidId: bidId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWorkplanbidCopy was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The ID of the work plan bid to copy | |
| **body** | [**CopyWorkPlanBid**](CopyWorkPlanBid)| body | |


### Return type

[**WorkPlanBid**](WorkPlanBid)


## postWorkforcemanagementBusinessunitWorkplanbidGroups



> [WorkPlanBidGroupResponse](WorkPlanBidGroupResponse) postWorkforcemanagementBusinessunitWorkplanbidGroups(businessUnitId, bidId, body)

Add a bid group in a given work plan bid



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids/{bidId}/groups  

Requires ANY permissions: 

* wfm:workPlanBidGroup:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let bidId: String = "" // The work plan bid id of the bid groups
let body: WorkPlanBidGroupCreate = new WorkPlanBidGroupCreate(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWorkplanbidGroups(businessUnitId: businessUnitId, bidId: bidId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWorkplanbidGroups was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **bidId** | **String**| The work plan bid id of the bid groups | |
| **body** | [**WorkPlanBidGroupCreate**](WorkPlanBidGroupCreate)| body | |


### Return type

[**WorkPlanBidGroupResponse**](WorkPlanBidGroupResponse)


## postWorkforcemanagementBusinessunitWorkplanbids



> [WorkPlanBid](WorkPlanBid) postWorkforcemanagementBusinessunitWorkplanbids(businessUnitId, body)

Create a new work plan bid



Wraps POST /api/v2/workforcemanagement/businessunits/{businessUnitId}/workplanbids  

Requires ANY permissions: 

* wfm:workPlanBid:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let body: CreateWorkPlanBid = new CreateWorkPlanBid(...) // The work plan bid to be created

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunitWorkplanbids(businessUnitId: businessUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunitWorkplanbids was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **body** | [**CreateWorkPlanBid**](CreateWorkPlanBid)| The work plan bid to be created | |


### Return type

[**WorkPlanBid**](WorkPlanBid)


## postWorkforcemanagementBusinessunits



> [BusinessUnitResponse](BusinessUnitResponse) postWorkforcemanagementBusinessunits(body, includeSchedulingDefaultMessageSeverities)

Add a new business unit

It may take a minute or two for a new business unit to be available for api operations



Wraps POST /api/v2/workforcemanagement/businessunits  

Requires ANY permissions: 

* wfm:businessUnit:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: CreateBusinessUnitRequest = new CreateBusinessUnitRequest(...) // body
let includeSchedulingDefaultMessageSeverities: Bool = true // Whether to include scheduling default message severities

// Code example
WorkforceManagementAPI.postWorkforcemanagementBusinessunits(body: body, includeSchedulingDefaultMessageSeverities: includeSchedulingDefaultMessageSeverities) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementBusinessunits was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**CreateBusinessUnitRequest**](CreateBusinessUnitRequest)| body | |
| **includeSchedulingDefaultMessageSeverities** | **Bool**| Whether to include scheduling default message severities | [optional] |


### Return type

[**BusinessUnitResponse**](BusinessUnitResponse)


## postWorkforcemanagementCalendarUrlIcs



> [CalendarUrlResponse](CalendarUrlResponse) postWorkforcemanagementCalendarUrlIcs(language)

Create a newly generated calendar link for the current user; if the current user has previously generated one, the generated link will be returned



Wraps POST /api/v2/workforcemanagement/calendar/url/ics  

Requires ALL permissions: 

* wfm:agentSchedule:sync
* wfm:agentSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let language: String = en-US // A language tag (which is sometimes referred to as a \"locale identifier\") to use to localize default activity code names in the ics-formatted calendar

// Code example
WorkforceManagementAPI.postWorkforcemanagementCalendarUrlIcs(language: language) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementCalendarUrlIcs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **language** | **String**| A language tag (which is sometimes referred to as a \"locale identifier\") to use to localize default activity code names in the ics-formatted calendar | [optional] |


### Return type

[**CalendarUrlResponse**](CalendarUrlResponse)


## postWorkforcemanagementHistoricaldataBulkRemoveJobs



> [HistoricalImportDeleteFilesJobResponse](HistoricalImportDeleteFilesJobResponse) postWorkforcemanagementHistoricaldataBulkRemoveJobs(body)

Delete the list of the historical data import entries



Wraps POST /api/v2/workforcemanagement/historicaldata/bulk/remove/jobs  

Requires ALL permissions: 

* wfm:historicalData:upload

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: HistoricalImportDeleteFilesJobRequest = new HistoricalImportDeleteFilesJobRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementHistoricaldataBulkRemoveJobs(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementHistoricaldataBulkRemoveJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**HistoricalImportDeleteFilesJobRequest**](HistoricalImportDeleteFilesJobRequest)| body | |


### Return type

[**HistoricalImportDeleteFilesJobResponse**](HistoricalImportDeleteFilesJobResponse)


## postWorkforcemanagementHistoricaldataValidate



> [ValidationServiceAsyncResponse](ValidationServiceAsyncResponse) postWorkforcemanagementHistoricaldataValidate(body)

Trigger validation process for historical import



Wraps POST /api/v2/workforcemanagement/historicaldata/validate  

Requires ALL permissions: 

* wfm:historicalData:upload

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: ValidationServiceRequest = new ValidationServiceRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementHistoricaldataValidate(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementHistoricaldataValidate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**ValidationServiceRequest**](ValidationServiceRequest)| body | |


### Return type

[**ValidationServiceAsyncResponse**](ValidationServiceAsyncResponse)


## postWorkforcemanagementIntegrationsHriTimeofftypesJobs



> [HrisTimeOffTypesResponse](HrisTimeOffTypesResponse) postWorkforcemanagementIntegrationsHriTimeofftypesJobs(hrisIntegrationId)

Get list of time off types configured in integration



Wraps POST /api/v2/workforcemanagement/integrations/hris/{hrisIntegrationId}/timeofftypes/jobs  

Requires ANY permissions: 

* wfm:integration:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let hrisIntegrationId: String = "" // The ID of the HRIS integration for which time off types are queried.

// Code example
WorkforceManagementAPI.postWorkforcemanagementIntegrationsHriTimeofftypesJobs(hrisIntegrationId: hrisIntegrationId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementIntegrationsHriTimeofftypesJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **hrisIntegrationId** | **String**| The ID of the HRIS integration for which time off types are queried. | |


### Return type

[**HrisTimeOffTypesResponse**](HrisTimeOffTypesResponse)


## postWorkforcemanagementManagementunitAgentsWorkplansQuery



> [AgentsWorkPlansResponse](AgentsWorkPlansResponse) postWorkforcemanagementManagementunitAgentsWorkplansQuery(managementUnitId, body, forceDownloadService)

Get agents work plans configuration



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/agents/workplans/query  

Requires ANY permissions: 

* wfm:workPlan:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let body: GetAgentsWorkPlansRequest = new GetAgentsWorkPlansRequest(...) // body
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitAgentsWorkplansQuery(managementUnitId: managementUnitId, body: body, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitAgentsWorkplansQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **body** | [**GetAgentsWorkPlansRequest**](GetAgentsWorkPlansRequest)| body | |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**AgentsWorkPlansResponse**](AgentsWorkPlansResponse)


## postWorkforcemanagementManagementunitAgentschedulesSearch



> [BuAsyncAgentSchedulesSearchResponse](BuAsyncAgentSchedulesSearchResponse) postWorkforcemanagementManagementunitAgentschedulesSearch(managementUnitId, body, forceAsync, forceDownloadService)

Query published schedules for given given time range for set of users



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/agentschedules/search  

Requires ANY permissions: 

* wfm:publishedSchedule:view
* wfm:schedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let body: BuSearchAgentSchedulesRequest = new BuSearchAgentSchedulesRequest(...) // body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitAgentschedulesSearch(managementUnitId: managementUnitId, body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitAgentschedulesSearch was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **body** | [**BuSearchAgentSchedulesRequest**](BuSearchAgentSchedulesRequest)| body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**BuAsyncAgentSchedulesSearchResponse**](BuAsyncAgentSchedulesSearchResponse)


## postWorkforcemanagementManagementunitHistoricaladherencequery



> [WfmHistoricalAdherenceResponse](WfmHistoricalAdherenceResponse) postWorkforcemanagementManagementunitHistoricaladherencequery(managementUnitId, body)

Request a historical adherence report

The maximum supported range for historical adherence queries is 31 days, or 7 days with includeExceptions &#x3D; true



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/historicaladherencequery  

Requires ANY permissions: 

* wfm:historicalAdherence:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit
let body: WfmHistoricalAdherenceQuery = new WfmHistoricalAdherenceQuery(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitHistoricaladherencequery(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitHistoricaladherencequery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |
| **body** | [**WfmHistoricalAdherenceQuery**](WfmHistoricalAdherenceQuery)| body | |


### Return type

[**WfmHistoricalAdherenceResponse**](WfmHistoricalAdherenceResponse)


## postWorkforcemanagementManagementunitMove



> [MoveManagementUnitResponse](MoveManagementUnitResponse) postWorkforcemanagementManagementunitMove(managementUnitId, body)

Move the requested management unit to a new business unit

Returns status 200 if the management unit is already in the requested business unit



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/move  

Requires ALL permissions: 

* wfm:managementUnit:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let body: MoveManagementUnitRequest = new MoveManagementUnitRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitMove(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitMove was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **body** | [**MoveManagementUnitRequest**](MoveManagementUnitRequest)| body | |


### Return type

[**MoveManagementUnitResponse**](MoveManagementUnitResponse)


## postWorkforcemanagementManagementunitSchedulesSearch



> [UserScheduleContainer](UserScheduleContainer) postWorkforcemanagementManagementunitSchedulesSearch(managementUnitId, body)

Query published schedules for given given time range for set of users



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/schedules/search  

Requires ANY permissions: 

* wfm:publishedSchedule:view
* wfm:schedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let body: UserListScheduleRequestBody = new UserListScheduleRequestBody(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitSchedulesSearch(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitSchedulesSearch was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **body** | [**UserListScheduleRequestBody**](UserListScheduleRequestBody)| body | |


### Return type

[**UserScheduleContainer**](UserScheduleContainer)


## postWorkforcemanagementManagementunitShrinkageJobs



> [WfmHistoricalShrinkageResponse](WfmHistoricalShrinkageResponse) postWorkforcemanagementManagementunitShrinkageJobs(managementUnitId, body)

Request a historical shrinkage report

The maximum supported range for historical shrinkage queries is up to 32 days. Historical Shrinkage for a given date range can be queried in two modes - granular and aggregated. To see granular shrinkage information, provide granularity in the request body. 



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/shrinkage/jobs  

Requires ANY permissions: 

* wfm:shrinkage:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit
let body: WfmHistoricalShrinkageRequest = new WfmHistoricalShrinkageRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitShrinkageJobs(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitShrinkageJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |
| **body** | [**WfmHistoricalShrinkageRequest**](WfmHistoricalShrinkageRequest)| body | |


### Return type

[**WfmHistoricalShrinkageResponse**](WfmHistoricalShrinkageResponse)


## postWorkforcemanagementManagementunitTimeofflimits



> [TimeOffLimit](TimeOffLimit) postWorkforcemanagementManagementunitTimeofflimits(managementUnitId, body)

Creates a new time off limit object under management unit.

Only one limit object is allowed under management unit, so an attempt to create second object will fail. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits instead



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeofflimits  

Requires ANY permissions: 

* wfm:timeOffLimit:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let body: CreateTimeOffLimitRequest = new CreateTimeOffLimitRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeofflimits(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeofflimits was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **body** | [**CreateTimeOffLimitRequest**](CreateTimeOffLimitRequest)| body | |


### Return type

[**TimeOffLimit**](TimeOffLimit)


## postWorkforcemanagementManagementunitTimeofflimitsValuesQuery



> [QueryTimeOffLimitValuesResponse](QueryTimeOffLimitValuesResponse) postWorkforcemanagementManagementunitTimeofflimitsValuesQuery(managementUnitId, body)

Retrieves time off limit related values based on a given set of filters. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/values/query instead



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeofflimits/values/query  

Requires ANY permissions: 

* wfm:timeOffLimit:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let body: QueryTimeOffLimitValuesRequest = new QueryTimeOffLimitValuesRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeofflimitsValuesQuery(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeofflimitsValuesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **body** | [**QueryTimeOffLimitValuesRequest**](QueryTimeOffLimitValuesRequest)| body | |


### Return type

[**QueryTimeOffLimitValuesResponse**](QueryTimeOffLimitValuesResponse)


## postWorkforcemanagementManagementunitTimeoffplans



> [TimeOffPlan](TimeOffPlan) postWorkforcemanagementManagementunitTimeoffplans(managementUnitId, body)

Creates a new time off plan. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeoffplans instead



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeoffplans  

Requires ANY permissions: 

* wfm:timeOffPlan:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit
let body: CreateTimeOffPlanRequest = new CreateTimeOffPlanRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffplans(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffplans was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |
| **body** | [**CreateTimeOffPlanRequest**](CreateTimeOffPlanRequest)| body | |


### Return type

[**TimeOffPlan**](TimeOffPlan)


## postWorkforcemanagementManagementunitTimeoffrequests



> [TimeOffRequestList](TimeOffRequestList) postWorkforcemanagementManagementunitTimeoffrequests(managementUnitId, body)

Create a new time off request



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeoffrequests  

Requires ANY permissions: 

* wfm:timeOffRequest:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let body: CreateAdminTimeOffRequest = new CreateAdminTimeOffRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffrequests(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffrequests was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **body** | [**CreateAdminTimeOffRequest**](CreateAdminTimeOffRequest)| body | |


### Return type

[**TimeOffRequestList**](TimeOffRequestList)


## postWorkforcemanagementManagementunitTimeoffrequestsEvaluateJobs



> [EvaluateTimeOffJobResponse](EvaluateTimeOffJobResponse) postWorkforcemanagementManagementunitTimeoffrequestsEvaluateJobs(managementUnitId, body)

Evaluate a list of time-off requests for auto-approval



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeoffrequests/evaluate/jobs  

Requires ANY permissions: 

* wfm:timeOffRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let body: EvaluateTimeOffRequest = new EvaluateTimeOffRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffrequestsEvaluateJobs(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffrequestsEvaluateJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **body** | [**EvaluateTimeOffRequest**](EvaluateTimeOffRequest)| body | |


### Return type

[**EvaluateTimeOffJobResponse**](EvaluateTimeOffJobResponse)


## postWorkforcemanagementManagementunitTimeoffrequestsIntegrationstatusQuery



> [UserTimeOffIntegrationStatusResponseListing](UserTimeOffIntegrationStatusResponseListing) postWorkforcemanagementManagementunitTimeoffrequestsIntegrationstatusQuery(managementUnitId, body)

Retrieves integration statuses for a list of time off requests



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeoffrequests/integrationstatus/query  

Requires ANY permissions: 

* wfm:timeOffRequest:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let body: QueryTimeOffIntegrationStatusRequest = new QueryTimeOffIntegrationStatusRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffrequestsIntegrationstatusQuery(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffrequestsIntegrationstatusQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **body** | [**QueryTimeOffIntegrationStatusRequest**](QueryTimeOffIntegrationStatusRequest)| body | |


### Return type

[**UserTimeOffIntegrationStatusResponseListing**](UserTimeOffIntegrationStatusResponseListing)


## postWorkforcemanagementManagementunitTimeoffrequestsQuery



> [TimeOffRequestListing](TimeOffRequestListing) postWorkforcemanagementManagementunitTimeoffrequestsQuery(managementUnitId, body, forceDownloadService)

Fetches time off requests matching the conditions specified in the request body

Request body requires one of the following: statuses &#x3D;&#x3D; [Pending] or date range to be specified and less than or equal to 33 days. All other fields are filters



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeoffrequests/query  

Requires ANY permissions: 

* wfm:timeOffRequest:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let body: TimeOffRequestQueryBody = new TimeOffRequestQueryBody(...) // body
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffrequestsQuery(managementUnitId: managementUnitId, body: body, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffrequestsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **body** | [**TimeOffRequestQueryBody**](TimeOffRequestQueryBody)| body | |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**TimeOffRequestListing**](TimeOffRequestListing)


## postWorkforcemanagementManagementunitTimeoffrequestsWaitlistpositionsQuery



> [WaitlistPositionListing](WaitlistPositionListing) postWorkforcemanagementManagementunitTimeoffrequestsWaitlistpositionsQuery(managementUnitId, body)

Retrieves daily waitlist position for a list of time off requests



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeoffrequests/waitlistpositions/query  

Requires ANY permissions: 

* wfm:timeOffRequest:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let body: QueryWaitlistPositionsRequest = new QueryWaitlistPositionsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffrequestsWaitlistpositionsQuery(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitTimeoffrequestsWaitlistpositionsQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **body** | [**QueryWaitlistPositionsRequest**](QueryWaitlistPositionsRequest)| body | |


### Return type

[**WaitlistPositionListing**](WaitlistPositionListing)


## postWorkforcemanagementManagementunitUserTimeoffbalanceJobs



> [TimeOffBalancesResponse](TimeOffBalancesResponse) postWorkforcemanagementManagementunitUserTimeoffbalanceJobs(managementUnitId, userId, body)

Query time off balances for a given user for specified activity code and dates



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/users/{userId}/timeoffbalance/jobs  

Requires ANY permissions: 

* wfm:timeOffRequest:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit
let userId: String = "" // The ID of the user
let body: TimeOffBalanceRequest = new TimeOffBalanceRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitUserTimeoffbalanceJobs(managementUnitId: managementUnitId, userId: userId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitUserTimeoffbalanceJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |
| **userId** | **String**| The ID of the user | |
| **body** | [**TimeOffBalanceRequest**](TimeOffBalanceRequest)| The request body | |


### Return type

[**TimeOffBalancesResponse**](TimeOffBalancesResponse)


## postWorkforcemanagementManagementunitUserTimeoffrequestTimeoffbalanceJobs



> [TimeOffBalancesResponse](TimeOffBalancesResponse) postWorkforcemanagementManagementunitUserTimeoffrequestTimeoffbalanceJobs(managementUnitId, userId, timeOffRequestId)

Query time off balances for dates spanned by a given time off request



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/users/{userId}/timeoffrequests/{timeOffRequestId}/timeoffbalance/jobs  

Requires ANY permissions: 

* wfm:timeOffRequest:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let userId: String = "" // The userId to whom the time off request applies.
let timeOffRequestId: String = "" // The time off request id.

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitUserTimeoffrequestTimeoffbalanceJobs(managementUnitId: managementUnitId, userId: userId, timeOffRequestId: timeOffRequestId) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitUserTimeoffrequestTimeoffbalanceJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **userId** | **String**| The userId to whom the time off request applies. | |
| **timeOffRequestId** | **String**| The time off request id. | |


### Return type

[**TimeOffBalancesResponse**](TimeOffBalancesResponse)


## postWorkforcemanagementManagementunitUserTimeoffrequestsEstimate



> [EstimateAvailableTimeOffResponse](EstimateAvailableTimeOffResponse) postWorkforcemanagementManagementunitUserTimeoffrequestsEstimate(managementUnitId, userId, body, includeOnly)

Estimates available time off for an agent



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/users/{userId}/timeoffrequests/estimate  

Requires ANY permissions: 

* wfm:timeOffRequest:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit
let userId: String = "" // The id of the user for whom the time off request estimate is requested
let body: EstimateAvailableTimeOffRequest = new EstimateAvailableTimeOffRequest(...) // body
let includeOnly: WorkforceManagementAPI.IncludeOnly_postWorkforcemanagementManagementunitUserTimeoffrequestsEstimate = WorkforceManagementAPI.IncludeOnly_postWorkforcemanagementManagementunitUserTimeoffrequestsEstimate.enummember // Limit response to the specified field

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitUserTimeoffrequestsEstimate(managementUnitId: managementUnitId, userId: userId, body: body, includeOnly: includeOnly) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitUserTimeoffrequestsEstimate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit | |
| **userId** | **String**| The id of the user for whom the time off request estimate is requested | |
| **body** | [**EstimateAvailableTimeOffRequest**](EstimateAvailableTimeOffRequest)| body | |
| **includeOnly** | **String**| Limit response to the specified field | [optional]<br />**Values**: overridedatetype ("overrideDateType") |


### Return type

[**EstimateAvailableTimeOffResponse**](EstimateAvailableTimeOffResponse)


## postWorkforcemanagementManagementunitWeekShifttradeMatch



> [MatchShiftTradeResponse](MatchShiftTradeResponse) postWorkforcemanagementManagementunitWeekShifttradeMatch(managementUnitId, weekDateId, tradeId, body)

Matches a shift trade. This route can only be called by the receiving agent

Deprecated. Use new route instead (/shifttrading/trades/{tradeId}/match/jobs)



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/weeks/{weekDateId}/shifttrades/{tradeId}/match  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let weekDateId: Date = new Date(...) // The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let tradeId: String = "" // The ID of the shift trade to update
let body: MatchShiftTradeRequest = new MatchShiftTradeRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitWeekShifttradeMatch(managementUnitId: managementUnitId, weekDateId: weekDateId, tradeId: tradeId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitWeekShifttradeMatch was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **weekDateId** | **Date**| The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **tradeId** | **String**| The ID of the shift trade to update | |
| **body** | [**MatchShiftTradeRequest**](MatchShiftTradeRequest)| body | |


### Return type

[**MatchShiftTradeResponse**](MatchShiftTradeResponse)


## postWorkforcemanagementManagementunitWeekShifttrades



> [ShiftTradeResponse](ShiftTradeResponse) postWorkforcemanagementManagementunitWeekShifttrades(managementUnitId, weekDateId, body)

Adds a shift trade

Deprecated. Use new route instead (/shifttrading/trades/jobs)



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/weeks/{weekDateId}/shifttrades  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let weekDateId: Date = new Date(...) // The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let body: AddShiftTradeRequest = new AddShiftTradeRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitWeekShifttrades(managementUnitId: managementUnitId, weekDateId: weekDateId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitWeekShifttrades was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **weekDateId** | **Date**| The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **body** | [**AddShiftTradeRequest**](AddShiftTradeRequest)| body | |


### Return type

[**ShiftTradeResponse**](ShiftTradeResponse)


## postWorkforcemanagementManagementunitWeekShifttradesSearch



> [SearchShiftTradesResponse](SearchShiftTradesResponse) postWorkforcemanagementManagementunitWeekShifttradesSearch(managementUnitId, weekDateId, body, forceDownloadService)

Searches for potential shift trade matches for the current agent

Deprecated. Use new route instead (/businessunits/{businessUnitId}/shifttrading/unmatched/search/jobs)



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/weeks/{weekDateId}/shifttrades/search  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let weekDateId: Date = new Date(...) // The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let body: SearchShiftTradesRequest = new SearchShiftTradesRequest(...) // body
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitWeekShifttradesSearch(managementUnitId: managementUnitId, weekDateId: weekDateId, body: body, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitWeekShifttradesSearch was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **weekDateId** | **Date**| The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **body** | [**SearchShiftTradesRequest**](SearchShiftTradesRequest)| body | |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**SearchShiftTradesResponse**](SearchShiftTradesResponse)


## postWorkforcemanagementManagementunitWeekShifttradesStateBulk



> [BulkUpdateShiftTradeStateResponse](BulkUpdateShiftTradeStateResponse) postWorkforcemanagementManagementunitWeekShifttradesStateBulk(managementUnitId, weekDateId, body, forceAsync)

Updates the state of a batch of shift trades

Admin functionality is not supported with \&quot;mine\&quot;. Deprecated. Use new route instead (/businessunits/{buId}/shifttrading/trades/state/bulk/jobs)



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/weeks/{weekDateId}/shifttrades/state/bulk  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate
* wfm:shiftTradeRequest:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let weekDateId: Date = new Date(...) // The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd
let body: BulkShiftTradeStateUpdateRequest = new BulkShiftTradeStateUpdateRequest(...) // body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitWeekShifttradesStateBulk(managementUnitId: managementUnitId, weekDateId: weekDateId, body: body, forceAsync: forceAsync) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitWeekShifttradesStateBulk was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **weekDateId** | **Date**| The start week date of the initiating shift in yyyy-MM-dd format. Dates are represented as an ISO-8601 string. For example: yyyy-MM-dd | |
| **body** | [**BulkShiftTradeStateUpdateRequest**](BulkShiftTradeStateUpdateRequest)| body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification.  For testing/app development purposes | [optional] |


### Return type

[**BulkUpdateShiftTradeStateResponse**](BulkUpdateShiftTradeStateResponse)


## postWorkforcemanagementManagementunitWorkplanCopy



> [WorkPlan](WorkPlan) postWorkforcemanagementManagementunitWorkplanCopy(managementUnitId, workPlanId, body)

Create a copy of work plan



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplans/{workPlanId}/copy  

Requires ANY permissions: 

* wfm:workPlan:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let workPlanId: String = "" // The ID of the work plan to create a copy
let body: CopyWorkPlan = new CopyWorkPlan(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitWorkplanCopy(managementUnitId: managementUnitId, workPlanId: workPlanId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitWorkplanCopy was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **workPlanId** | **String**| The ID of the work plan to create a copy | |
| **body** | [**CopyWorkPlan**](CopyWorkPlan)| body | |


### Return type

[**WorkPlan**](WorkPlan)


## postWorkforcemanagementManagementunitWorkplanValidate



> [ValidateWorkPlanResponse](ValidateWorkPlanResponse) postWorkforcemanagementManagementunitWorkplanValidate(managementUnitId, workPlanId, body, expand)

Validate Work Plan



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplans/{workPlanId}/validate  

Requires ANY permissions: 

* wfm:workPlan:add
* wfm:workPlan:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let workPlanId: String = "" // The ID of the work plan to validate. For new work plan, use the word 'new' for the ID.
let body: WorkPlanValidationRequest = new WorkPlanValidationRequest(...) // body
let expand: [String] = [""] // 

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitWorkplanValidate(managementUnitId: managementUnitId, workPlanId: workPlanId, body: body, expand: expand) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitWorkplanValidate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **workPlanId** | **String**| The ID of the work plan to validate. For new work plan, use the word 'new' for the ID. | |
| **body** | [**WorkPlanValidationRequest**](WorkPlanValidationRequest)| body | |
| **expand** | [**[String]**](String)|  | [optional]<br />**Values**: messages ("messages") |


### Return type

[**ValidateWorkPlanResponse**](ValidateWorkPlanResponse)


## postWorkforcemanagementManagementunitWorkplanrotationCopy



> [WorkPlanRotationResponse](WorkPlanRotationResponse) postWorkforcemanagementManagementunitWorkplanrotationCopy(managementUnitId, workPlanRotationId, body)

Create a copy of work plan rotation



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplanrotations/{workPlanRotationId}/copy  

Requires ANY permissions: 

* wfm:workPlanRotation:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let workPlanRotationId: String = "" // The ID of the work plan rotation to create a copy
let body: CopyWorkPlanRotationRequest = new CopyWorkPlanRotationRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitWorkplanrotationCopy(managementUnitId: managementUnitId, workPlanRotationId: workPlanRotationId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitWorkplanrotationCopy was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **workPlanRotationId** | **String**| The ID of the work plan rotation to create a copy | |
| **body** | [**CopyWorkPlanRotationRequest**](CopyWorkPlanRotationRequest)| body | |


### Return type

[**WorkPlanRotationResponse**](WorkPlanRotationResponse)


## postWorkforcemanagementManagementunitWorkplanrotations



> [WorkPlanRotationResponse](WorkPlanRotationResponse) postWorkforcemanagementManagementunitWorkplanrotations(managementUnitId, body)

Create a new work plan rotation



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplanrotations  

Requires ANY permissions: 

* wfm:workPlanRotation:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let body: AddWorkPlanRotationRequest = new AddWorkPlanRotationRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitWorkplanrotations(managementUnitId: managementUnitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitWorkplanrotations was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **body** | [**AddWorkPlanRotationRequest**](AddWorkPlanRotationRequest)| body | |


### Return type

[**WorkPlanRotationResponse**](WorkPlanRotationResponse)


## postWorkforcemanagementManagementunitWorkplans



> [WorkPlan](WorkPlan) postWorkforcemanagementManagementunitWorkplans(managementUnitId, body, validationMode)

Create a new work plan



Wraps POST /api/v2/workforcemanagement/managementunits/{managementUnitId}/workplans  

Requires ANY permissions: 

* wfm:workPlan:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit, or 'mine' for the management unit of the logged-in user.
let body: CreateWorkPlan = new CreateWorkPlan(...) // body
let validationMode: WorkforceManagementAPI.ValidationMode_postWorkforcemanagementManagementunitWorkplans = WorkforceManagementAPI.ValidationMode_postWorkforcemanagementManagementunitWorkplans.enummember // Allows to create work plan even if the validation result is invalid

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunitWorkplans(managementUnitId: managementUnitId, body: body, validationMode: validationMode) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunitWorkplans was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit, or 'mine' for the management unit of the logged-in user. | |
| **body** | [**CreateWorkPlan**](CreateWorkPlan)| body | |
| **validationMode** | **String**| Allows to create work plan even if the validation result is invalid | [optional]<br />**Values**: ignore ("Ignore") |


### Return type

[**WorkPlan**](WorkPlan)


## postWorkforcemanagementManagementunits



> [ManagementUnit](ManagementUnit) postWorkforcemanagementManagementunits(body)

Add a management unit

It may take a minute or two for a new management unit to be available for api operations



Wraps POST /api/v2/workforcemanagement/managementunits  

Requires ALL permissions: 

* wfm:managementUnit:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: CreateManagementUnitApiRequest = new CreateManagementUnitApiRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementManagementunits(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementManagementunits was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**CreateManagementUnitApiRequest**](CreateManagementUnitApiRequest)| body | |


### Return type

[**ManagementUnit**](ManagementUnit)


## postWorkforcemanagementNotificationsUpdate



> [UpdateNotificationsResponse](UpdateNotificationsResponse) postWorkforcemanagementNotificationsUpdate(body)

Mark a list of notifications as read or unread



Wraps POST /api/v2/workforcemanagement/notifications/update  

Requires NO permissions: 


### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: UpdateNotificationsRequest = new UpdateNotificationsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementNotificationsUpdate(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementNotificationsUpdate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**UpdateNotificationsRequest**](UpdateNotificationsRequest)| body | |


### Return type

[**UpdateNotificationsResponse**](UpdateNotificationsResponse)


## postWorkforcemanagementSchedules



> [UserScheduleContainer](UserScheduleContainer) postWorkforcemanagementSchedules(body)

Get published schedule for the current user



Wraps POST /api/v2/workforcemanagement/schedules  

Requires ANY permissions: 

* wfm:agentSchedule:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: CurrentUserScheduleRequestBody = new CurrentUserScheduleRequestBody(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementSchedules(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementSchedules was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**CurrentUserScheduleRequestBody**](CurrentUserScheduleRequestBody)| body | [optional] |


### Return type

[**UserScheduleContainer**](UserScheduleContainer)


## postWorkforcemanagementSelfscheduleJobs



> [SelfScheduleJob](SelfScheduleJob) postWorkforcemanagementSelfscheduleJobs(body)

Agent starts an async job to edit a shift request by updating the start time of one or more activities.



Wraps POST /api/v2/workforcemanagement/selfschedule/jobs  

Requires ANY permissions: 

* wfm:agentSelfScheduleJob:add

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: SelfScheduleJobRequest = new SelfScheduleJobRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementSelfscheduleJobs(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementSelfscheduleJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**SelfScheduleJobRequest**](SelfScheduleJobRequest)| The request body | |


### Return type

[**SelfScheduleJob**](SelfScheduleJob)


## postWorkforcemanagementSelfscheduleOffersJobs



> [SelfScheduleOffersJob](SelfScheduleOffersJob) postWorkforcemanagementSelfscheduleOffersJobs(body)

Agent starts async job to search for best time for offers



Wraps POST /api/v2/workforcemanagement/selfschedule/offers/jobs  

Requires ANY permissions: 

* wfm:agentSelfScheduleOffers:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: SelfScheduleOffersJobRequest = new SelfScheduleOffersJobRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementSelfscheduleOffersJobs(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementSelfscheduleOffersJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**SelfScheduleOffersJobRequest**](SelfScheduleOffersJobRequest)| The request body | |


### Return type

[**SelfScheduleOffersJob**](SelfScheduleOffersJob)


## postWorkforcemanagementShifttradingTradeJobs



> [ShiftTradeUpdateTradeJobResponse](ShiftTradeUpdateTradeJobResponse) postWorkforcemanagementShifttradingTradeJobs(tradeId, body, forceAsync)

Updates a shift trade. This route can only be called by the initiating user



Wraps POST /api/v2/workforcemanagement/shifttrading/trades/{tradeId}/jobs  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let tradeId: String = "" // The ID of the shift trade to update
let body: UpdateShiftTradeJobRequest = new UpdateShiftTradeJobRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementShifttradingTradeJobs(tradeId: tradeId, body: body, forceAsync: forceAsync) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementShifttradingTradeJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tradeId** | **String**| The ID of the shift trade to update | |
| **body** | [**UpdateShiftTradeJobRequest**](UpdateShiftTradeJobRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |


### Return type

[**ShiftTradeUpdateTradeJobResponse**](ShiftTradeUpdateTradeJobResponse)


## postWorkforcemanagementShifttradingTradeMatchJobs



> [ShiftTradeMatchTradeJobResponse](ShiftTradeMatchTradeJobResponse) postWorkforcemanagementShifttradingTradeMatchJobs(tradeId, body, forceAsync)

Matches a shift trade. This route can only be called by the receiving user



Wraps POST /api/v2/workforcemanagement/shifttrading/trades/{tradeId}/match/jobs  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let tradeId: String = "" // The ID of the shift trade to match
let body: MatchShiftTradeJobRequest = new MatchShiftTradeJobRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementShifttradingTradeMatchJobs(tradeId: tradeId, body: body, forceAsync: forceAsync) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementShifttradingTradeMatchJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tradeId** | **String**| The ID of the shift trade to match | |
| **body** | [**MatchShiftTradeJobRequest**](MatchShiftTradeJobRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |


### Return type

[**ShiftTradeMatchTradeJobResponse**](ShiftTradeMatchTradeJobResponse)


## postWorkforcemanagementShifttradingTradeStateJobs



> [ShiftTradeUpdateTradeStateJobResponse](ShiftTradeUpdateTradeStateJobResponse) postWorkforcemanagementShifttradingTradeStateJobs(tradeId, body, forceAsync)

Update trade state by a user



Wraps POST /api/v2/workforcemanagement/shifttrading/trades/{tradeId}/state/jobs  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let tradeId: String = "" // The ID of the shift trade to update state
let body: UpdateShiftTradeStateJobRequest = new UpdateShiftTradeStateJobRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementShifttradingTradeStateJobs(tradeId: tradeId, body: body, forceAsync: forceAsync) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementShifttradingTradeStateJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **tradeId** | **String**| The ID of the shift trade to update state | |
| **body** | [**UpdateShiftTradeStateJobRequest**](UpdateShiftTradeStateJobRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |


### Return type

[**ShiftTradeUpdateTradeStateJobResponse**](ShiftTradeUpdateTradeStateJobResponse)


## postWorkforcemanagementShifttradingTradesJobs



> [ShiftTradeAddTradeJobResponse](ShiftTradeAddTradeJobResponse) postWorkforcemanagementShifttradingTradesJobs(body, forceAsync)

Add a shift trade job



Wraps POST /api/v2/workforcemanagement/shifttrading/trades/jobs  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AddShiftTradeJobRequest = new AddShiftTradeJobRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementShifttradingTradesJobs(body: body, forceAsync: forceAsync) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementShifttradingTradesJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AddShiftTradeJobRequest**](AddShiftTradeJobRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |


### Return type

[**ShiftTradeAddTradeJobResponse**](ShiftTradeAddTradeJobResponse)


## postWorkforcemanagementShifttradingTradesMineQueryJobs



> [ShiftTradeQueryAgentTradesJobResponse](ShiftTradeQueryAgentTradesJobResponse) postWorkforcemanagementShifttradingTradesMineQueryJobs(body, forceAsync, forceDownloadService)

Retrieve all my shift trades where I am either the initiating or receiving user



Wraps POST /api/v2/workforcemanagement/shifttrading/trades/mine/query/jobs  

Requires ANY permissions: 

* wfm:agentShiftTradeRequest:participate

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: QueryAgentShiftTradeListJobRequest = new QueryAgentShiftTradeListJobRequest(...) // The request body
let forceAsync: Bool = true // Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes
let forceDownloadService: Bool = true // Force the result of this operation to be sent via download service. For testing/app development purposes

// Code example
WorkforceManagementAPI.postWorkforcemanagementShifttradingTradesMineQueryJobs(body: body, forceAsync: forceAsync, forceDownloadService: forceDownloadService) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementShifttradingTradesMineQueryJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**QueryAgentShiftTradeListJobRequest**](QueryAgentShiftTradeListJobRequest)| The request body | |
| **forceAsync** | **Bool**| Force the result of this operation to be sent asynchronously via notification. For testing/app development purposes | [optional] |
| **forceDownloadService** | **Bool**| Force the result of this operation to be sent via download service. For testing/app development purposes | [optional] |


### Return type

[**ShiftTradeQueryAgentTradesJobResponse**](ShiftTradeQueryAgentTradesJobResponse)


## postWorkforcemanagementTeamAdherenceHistorical



> [WfmHistoricalAdherenceResponse](WfmHistoricalAdherenceResponse) postWorkforcemanagementTeamAdherenceHistorical(teamId, body)

Request a teams historical adherence report

The maximum supported range for historical adherence queries is 31 days, or 7 days with includeExceptions &#x3D; true



Wraps POST /api/v2/workforcemanagement/teams/{teamId}/adherence/historical  

Requires ANY permissions: 

* wfm:historicalAdherence:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let teamId: String = "" // The ID of the team
let body: WfmHistoricalAdherenceQueryForTeams = new WfmHistoricalAdherenceQueryForTeams(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementTeamAdherenceHistorical(teamId: teamId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementTeamAdherenceHistorical was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **teamId** | **String**| The ID of the team | |
| **body** | [**WfmHistoricalAdherenceQueryForTeams**](WfmHistoricalAdherenceQueryForTeams)| body | |


### Return type

[**WfmHistoricalAdherenceResponse**](WfmHistoricalAdherenceResponse)


## postWorkforcemanagementTeamShrinkageJobs



> [WfmHistoricalShrinkageResponse](WfmHistoricalShrinkageResponse) postWorkforcemanagementTeamShrinkageJobs(teamId, body)

Request a historical shrinkage report

The maximum supported range for historical shrinkage queries is up to 32 days



Wraps POST /api/v2/workforcemanagement/teams/{teamId}/shrinkage/jobs  

Requires ANY permissions: 

* wfm:shrinkage:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let teamId: String = "" // The ID of the team
let body: WfmHistoricalShrinkageTeamsRequest = new WfmHistoricalShrinkageTeamsRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementTeamShrinkageJobs(teamId: teamId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementTeamShrinkageJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **teamId** | **String**| The ID of the team | |
| **body** | [**WfmHistoricalShrinkageTeamsRequest**](WfmHistoricalShrinkageTeamsRequest)| body | |


### Return type

[**WfmHistoricalShrinkageResponse**](WfmHistoricalShrinkageResponse)


## postWorkforcemanagementTimeoffbalanceJobs



> [TimeOffBalancesResponse](TimeOffBalancesResponse) postWorkforcemanagementTimeoffbalanceJobs(body)

Query time off balances for the current user for specified activity code and dates



Wraps POST /api/v2/workforcemanagement/timeoffbalance/jobs  

Requires ANY permissions: 

* wfm:agentTimeOffRequest:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: TimeOffBalanceRequest = new TimeOffBalanceRequest(...) // The request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementTimeoffbalanceJobs(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementTimeoffbalanceJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**TimeOffBalanceRequest**](TimeOffBalanceRequest)| The request body | |


### Return type

[**TimeOffBalancesResponse**](TimeOffBalancesResponse)


## postWorkforcemanagementTimeofflimitsAvailableQuery



> [AvailableTimeOffResponse](AvailableTimeOffResponse) postWorkforcemanagementTimeofflimitsAvailableQuery(body)

Queries available time off for the current user



Wraps POST /api/v2/workforcemanagement/timeofflimits/available/query  

Requires ANY permissions: 

* wfm:agentTimeOffRequest:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: AvailableTimeOffRequest = new AvailableTimeOffRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementTimeofflimitsAvailableQuery(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementTimeofflimitsAvailableQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**AvailableTimeOffRequest**](AvailableTimeOffRequest)| body | |


### Return type

[**AvailableTimeOffResponse**](AvailableTimeOffResponse)


## postWorkforcemanagementTimeoffrequests



> [TimeOffRequestResponse](TimeOffRequestResponse) postWorkforcemanagementTimeoffrequests(body)

Create a time off request for the current user



Wraps POST /api/v2/workforcemanagement/timeoffrequests  

Requires ANY permissions: 

* wfm:agentTimeOffRequest:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: CreateAgentTimeOffRequest = new CreateAgentTimeOffRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementTimeoffrequests(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementTimeoffrequests was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**CreateAgentTimeOffRequest**](CreateAgentTimeOffRequest)| body | |


### Return type

[**TimeOffRequestResponse**](TimeOffRequestResponse)


## postWorkforcemanagementTimeoffrequestsEstimate



> [EstimateAvailableTimeOffResponse](EstimateAvailableTimeOffResponse) postWorkforcemanagementTimeoffrequestsEstimate(body, includeOnly)

Estimates available time off for current user



Wraps POST /api/v2/workforcemanagement/timeoffrequests/estimate  

Requires ANY permissions: 

* wfm:agentTimeOffRequest:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: EstimateAvailableTimeOffRequest = new EstimateAvailableTimeOffRequest(...) // body
let includeOnly: WorkforceManagementAPI.IncludeOnly_postWorkforcemanagementTimeoffrequestsEstimate = WorkforceManagementAPI.IncludeOnly_postWorkforcemanagementTimeoffrequestsEstimate.enummember // Limit response to the specified field

// Code example
WorkforceManagementAPI.postWorkforcemanagementTimeoffrequestsEstimate(body: body, includeOnly: includeOnly) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementTimeoffrequestsEstimate was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**EstimateAvailableTimeOffRequest**](EstimateAvailableTimeOffRequest)| body | |
| **includeOnly** | **String**| Limit response to the specified field | [optional]<br />**Values**: overridedatetype ("overrideDateType") |


### Return type

[**EstimateAvailableTimeOffResponse**](EstimateAvailableTimeOffResponse)


## postWorkforcemanagementTimeoffrequestsIntegrationstatusQuery



> [TimeOffIntegrationStatusResponseListing](TimeOffIntegrationStatusResponseListing) postWorkforcemanagementTimeoffrequestsIntegrationstatusQuery(body)

Retrieves integration statuses for a list of current user time off requests



Wraps POST /api/v2/workforcemanagement/timeoffrequests/integrationstatus/query  

Requires ANY permissions: 

* wfm:agentTimeOffRequest:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: CurrentUserTimeOffIntegrationStatusRequest = new CurrentUserTimeOffIntegrationStatusRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementTimeoffrequestsIntegrationstatusQuery(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementTimeoffrequestsIntegrationstatusQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**CurrentUserTimeOffIntegrationStatusRequest**](CurrentUserTimeOffIntegrationStatusRequest)| body | |


### Return type

[**TimeOffIntegrationStatusResponseListing**](TimeOffIntegrationStatusResponseListing)


## postWorkforcemanagementUnavailabletimesQuery



> [UnavailableTimeListing](UnavailableTimeListing) postWorkforcemanagementUnavailabletimesQuery(body)

Get agent unavailable times



Wraps POST /api/v2/workforcemanagement/unavailabletimes/query  

Requires ANY permissions: 

* wfm:agentUnavailableTimes:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: QueryAgentUnavailableTimesRequest = new QueryAgentUnavailableTimesRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementUnavailabletimesQuery(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementUnavailabletimesQuery was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**QueryAgentUnavailableTimesRequest**](QueryAgentUnavailableTimesRequest)| body | |


### Return type

[**UnavailableTimeListing**](UnavailableTimeListing)


## postWorkforcemanagementUnavailabletimesValidationJobs



> [ValidateAgentUnavailableTimesResponse](ValidateAgentUnavailableTimesResponse) postWorkforcemanagementUnavailabletimesValidationJobs(body)

Validates proposed changes to an agent&#39;s unavailable time spans against scheduling rules and constraints for a specific week



Wraps POST /api/v2/workforcemanagement/unavailabletimes/validation/jobs  

Requires ANY permissions: 

* wfm:agentUnavailableTimes:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: ValidateAgentUnavailableTimesRequest = new ValidateAgentUnavailableTimesRequest(...) // body

// Code example
WorkforceManagementAPI.postWorkforcemanagementUnavailabletimesValidationJobs(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementUnavailabletimesValidationJobs was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**ValidateAgentUnavailableTimesRequest**](ValidateAgentUnavailableTimesRequest)| body | |


### Return type

[**ValidateAgentUnavailableTimesResponse**](ValidateAgentUnavailableTimesResponse)


## postWorkforcemanagementUsersActivity



> [UserActivityListing](UserActivityListing) postWorkforcemanagementUsersActivity(body)

Get a list of UserScheduleAdherence records for the requested users



Wraps POST /api/v2/workforcemanagement/users/activity  

Requires ANY permissions: 

* analytics:userObservation:view

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let body: UsersActivityRequest = new UsersActivityRequest(...) // Request body

// Code example
WorkforceManagementAPI.postWorkforcemanagementUsersActivity(body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.postWorkforcemanagementUsersActivity was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **body** | [**UsersActivityRequest**](UsersActivityRequest)| Request body | |


### Return type

[**UserActivityListing**](UserActivityListing)


## putWorkforcemanagementAgentIntegrationsHris



> [AgentIntegrationsResponse](AgentIntegrationsResponse) putWorkforcemanagementAgentIntegrationsHris(agentId, body)

Update integrations for agent



Wraps PUT /api/v2/workforcemanagement/agents/{agentId}/integrations/hris  

Requires ANY permissions: 

* wfm:agent:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let agentId: String = "" // The ID of the agent
let body: AgentIntegrationsRequest = new AgentIntegrationsRequest(...) // body

// Code example
WorkforceManagementAPI.putWorkforcemanagementAgentIntegrationsHris(agentId: agentId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.putWorkforcemanagementAgentIntegrationsHris was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **agentId** | **String**| The ID of the agent | |
| **body** | [**AgentIntegrationsRequest**](AgentIntegrationsRequest)| body | |


### Return type

[**AgentIntegrationsResponse**](AgentIntegrationsResponse)


## putWorkforcemanagementBusinessunitTimeofflimitValues



> [BuTimeOffLimitResponse](BuTimeOffLimitResponse) putWorkforcemanagementBusinessunitTimeofflimitValues(businessUnitId, timeOffLimitId, body)

Sets daily values for a date range of time-off limit object

Note that only limit daily values can be set through API, allocated and waitlisted values are read-only for time-off limit API



Wraps PUT /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/values  

Requires ANY permissions: 

* wfm:timeOffLimit:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let businessUnitId: String = "" // The ID of the business unit
let timeOffLimitId: String = "" // The ID of the time-off limit object to set values for
let body: BuSetTimeOffLimitValuesRequest = new BuSetTimeOffLimitValuesRequest(...) // body

// Code example
WorkforceManagementAPI.putWorkforcemanagementBusinessunitTimeofflimitValues(businessUnitId: businessUnitId, timeOffLimitId: timeOffLimitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.putWorkforcemanagementBusinessunitTimeofflimitValues was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **businessUnitId** | **String**| The ID of the business unit | |
| **timeOffLimitId** | **String**| The ID of the time-off limit object to set values for | |
| **body** | [**BuSetTimeOffLimitValuesRequest**](BuSetTimeOffLimitValuesRequest)| body | |


### Return type

[**BuTimeOffLimitResponse**](BuTimeOffLimitResponse)


## putWorkforcemanagementManagementunitTimeofflimitValues



> [TimeOffLimit](TimeOffLimit) putWorkforcemanagementManagementunitTimeofflimitValues(managementUnitId, timeOffLimitId, body)

Sets daily values for a date range of time off limit object

Note that only limit daily values can be set through API, allocated and waitlisted values are read-only for time off limit API. Deprecated: Use /api/v2/workforcemanagement/businessunits/{businessUnitId}/timeofflimits/{timeOffLimitId}/values instead



Wraps PUT /api/v2/workforcemanagement/managementunits/{managementUnitId}/timeofflimits/{timeOffLimitId}/values  

Requires ANY permissions: 

* wfm:timeOffLimit:edit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let managementUnitId: String = "" // The ID of the management unit.
let timeOffLimitId: String = "" // The ID of the time off limit object to set values for
let body: SetTimeOffLimitValuesRequest = new SetTimeOffLimitValuesRequest(...) // body

// Code example
WorkforceManagementAPI.putWorkforcemanagementManagementunitTimeofflimitValues(managementUnitId: managementUnitId, timeOffLimitId: timeOffLimitId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.putWorkforcemanagementManagementunitTimeofflimitValues was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **managementUnitId** | **String**| The ID of the management unit. | |
| **timeOffLimitId** | **String**| The ID of the time off limit object to set values for | |
| **body** | [**SetTimeOffLimitValuesRequest**](SetTimeOffLimitValuesRequest)| body | |


### Return type

[**TimeOffLimit**](TimeOffLimit)


## putWorkforcemanagementSchedulebidPreference



> [AgentScheduleBiddingPreferenceResponse](AgentScheduleBiddingPreferenceResponse) putWorkforcemanagementSchedulebidPreference(bidId, body)

Update an agent&#39;s schedule set preference



Wraps PUT /api/v2/workforcemanagement/schedulebids/{bidId}/preference  

Requires ANY permissions: 

* wfm:agentScheduleBid:submit

### Example

```{"language":"swift"}
import PureCloudPlatformClientV2

PureCloudPlatformClientV2API.basePath = "https://api.mypurecloud.com"
PureCloudPlatformClientV2API.accessToken = "YOUR_ACCESS_TOKEN"

let bidId: String = "" // The ID of the schedule bid
let body: UpdateAgentScheduleBiddingPreference = new UpdateAgentScheduleBiddingPreference(...) // body

// Code example
WorkforceManagementAPI.putWorkforcemanagementSchedulebidPreference(bidId: bidId, body: body) { (response, error) in
    if let error = error {
        dump(error)
    } else if let response = response {
        print("WorkforceManagementAPI.putWorkforcemanagementSchedulebidPreference was successful")
        dump(response)
    }
}
```

### Parameters


| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **bidId** | **String**| The ID of the schedule bid | |
| **body** | [**UpdateAgentScheduleBiddingPreference**](UpdateAgentScheduleBiddingPreference)| body | |


### Return type

[**AgentScheduleBiddingPreferenceResponse**](AgentScheduleBiddingPreferenceResponse)


_PureCloudPlatformClientV2@210.1.0_

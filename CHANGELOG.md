# Changelog

All notable changes per release. Versions follow [semver](https://semver.org).

## v0.34.0, 2027-01-01

- Breaking: the `Overrides` field on `PermittedAgentPlatformSettingsResponseModel` is now `*PermittedConversationInitiationClientDataConfig` instead of `*PermittedAgentPlatformSettingsResponseModel_Overrides`.
- Breaking: removed the `PermittedAgentPlatformSettingsResponseModel_Overrides` union type and its methods `AsConversationInitiationClientDataConfigOutput`, `AsWithheld`, `FromConversationInitiationClientDataConfigOutput`, `FromWithheld`, `MergeConversationInitiationClientDataConfigOutput`, `MergeWithheld`, `MarshalJSON` and `UnmarshalJSON`.
- Added `PermittedConversationInitiationClientDataConfig` with the fields `ConversationConfigOverride`, `CustomLlmExtraBody`, `EnableConversationInitiationClientDataFromWebhook`, `EnableProcedureIdsFromClient` and `EnableStartingWorkflowNodeIdFromClient`.
- Added `PermittedConversationConfigClientOverrideConfig` with the `Agent`, `Asr`, `Tts` and `Turn` variants, and `PermittedConversationConfigOverrideConfig` with a `MaxDurationSeconds` variant.
- Regenerated `client.gen.go` from the updated spec.

## v0.33.0, 2026-12-24

- Breaking: `ReceptionCreateTransferRuleRequest.PhoneNumber`, `ReceptionTransferRule.PhoneNumber` and `ReceptionUpdateTransferRuleRequest.PhoneNumber` are now `*PhoneNumberNullable` instead of `string`.
- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gain methods for the new routes, so custom implementations and mocks must add them.
- Added ticket custom field routes on `Client` and `ClientWithResponses`: `ListTicketCustomFieldDefinitions`, `CreateTicketCustomFieldDefinition` and `UpdateTicketCustomFieldDefinition`, with `WithBody`, `WithResponse`, `New...Request` and `Parse...Response` helpers.
- Added ticket custom field types such as `TicketCustomFieldDefinitionResponse`, `TicketCustomFieldType`, `CreateTextTicketCustomFieldRequest`, `CreateSelectTicketCustomFieldRequest`, `UpdateTicketCustomFieldRequest` and `TicketCustomFieldChangedEventResponse`.
- Added the `CustomFields` field on `CreateTicketRequest`, `UpdateTicketRequest`, `GetTicketResponse` and `TicketListItemResponse`.
- Added the dubbing language update route: `DubbingLanguageUpdate`, `DubbingLanguageUpdateWithBody` and the `WithResponse` variants, with `DubbingLanguageUpdateParams` and `DubbingLanguageUpdateResponse`.
- Added the `Lipsync` field on `DubbingLanguageResponse` and on the dubbing create and regenerate body types, with `DubbingLanguageLipsync` and its status constants.
- Added `DisableVoiceCloning` on `DubbingProjectResponse`, `BodyCreateDubbingProjectV1DubbingProjectPost` and `VoiceSettings`, plus `VoiceSettings.Speakers`, `SpeakerVoiceConfig` and `SpeakerVoiceChange`.
- Added the `Disabled` and `DisabledReason` fields on dubbing transcript segment types.
- Added `TransferMethod`, `SipUri` and `Extension` fields on the reception transfer rule request and response types, with `ReceptionTransferMethod`.
- Added the `DictationEnabled` field on `WidgetConfigInput`, `WidgetConfigOutput` and `WidgetConfigResponseModel`.
- Added `AuditActivityNameEmailSignInCodeSet`, `AuditActivityNameEmailSignInCredentialsRevocation` and `AuditActivityNameEmailSignInLinkGeneration`.

## v0.32.0, 2026-12-23

- Breaking: `ClientInterface` and `ClientWithResponsesInterface` gain methods for the new scoped routes, so custom implementations and mocks of these interfaces must add them.
- Added scoped agent routes on `Client` and `ClientWithResponses`: `GetAgentScopedRoute`, `PatchAgentScopedRoute`, `CreateAgentDraftScopedRoute`, `MergePreviewScopedRoute`, `RebasePreviewScopedRoute` and `GetAgentLlmExpectedCostCalculationScoped`, each with the matching `WithBody`, `WithResponse`, `New...Request` and `Parse...Response` helpers where the route takes a body or returns a response.
- Added scoped read routes: `GetConversationHistoryRouteScoped`, `ResolveConversationReferenceRouteScoped`, `GetTestInvocationRouteScoped` and `ListTestInvocationsRouteScoped`, with their params and response types.
- Added request types `BodyPatchAgentScopedRoute`, `BodyCreateAgentDraftScopedRoute`, `PatchAgentScopedRouteJSONRequestBody`, `CreateAgentDraftScopedRouteJSONRequestBody` and `GetAgentLlmExpectedCostCalculationScopedJSONRequestBody`.
- Added the `Permitted*` response models returned by the scoped routes, such as `PermittedAgentConfigAPIModel`, `PermittedAgentPlatformSettingsResponseModel`, `PermittedAgentWorkflowResponseModel`, `PermittedConversationConfig`, `PermittedConversationHistoryMetadataCommonModel` and `PermittedConversationInitiationClientDataRequest`.
- Added `JsonValue`.
- Added the `Weight` field on `ConversationHistoryEvaluationCriteriaResultCommonModel` and the `WaitForAck` field on `InboundSIPTrunkConfigRequestModel` and `GetPhoneNumberInboundSIPTrunkConfigResponseModel`.
- Added the `DubbingProjectResponseStatusRejected` and `LLMGpt63Astra` constants.
- Regenerated `client.gen.go` from the updated spec, which also reorders much of the generated file.

## v0.31.0, 2026-12-22

- Breaking: `AgentPlatformSettingsRequestModel.AnalysisLlm`, `AgentPlatformSettingsResponseModel.AnalysisLlm`, `AnalysisProperty.Llm`, `PromptEvaluationCriteria.Llm`, `UserDataCollectionAnalysisItemInput.Llm`, `UserDataCollectionAnalysisItemOutput.Llm` and `UserEvaluationAnalysisItem.Llm` are now `*AnalysisLLM` instead of `*LLM`.
- Added `AnalysisLLM` with its `Valid` method and 26 model constants, such as `AnalysisLLMClaudeSonnet55`, `AnalysisLLMGemini38Flash` and `AnalysisLLMGpt61Terra`.
- Breaking: `DubbingProjectResponse.Warnings` is now `*[]DubbingProjectResponse_Warnings_Item` instead of `*[]VoicesNotPermittedWarning`. Added that union type with `AsVoicesNotPermittedWarning`, `AsLyricsNotPermittedWarning`, the matching `From` and `Merge` methods, `Discriminator`, `ValueByDiscriminator`, `MarshalJSON` and `UnmarshalJSON`.
- Breaking: removed the `Message`, `SpeakerIds` and `Type` fields from `VoicesNotPermittedWarning`.
- Added `DubbingLanguageResponse_Warnings_Item`, a union of `VoicesNotPermittedWarning` and `LyricsNotPermittedWarning`, with the same methods.
- Added `LyricsNotPermittedWarning`, `LyricsNotPermittedWarningType` and `LyricsNotPermittedWarningTypeLyricsNotPermitted`.
- Added `LLMGeminiHelium`.
- Added the `CreatedByUserId` field on `CampaignResponse` and the `CustomerPhoneNumber` field on `WhatsAppConversationInfo`.

## v0.30.0, 2026-12-19

- Added the receptionist conversation endpoints on `Client`: `ReceptionListConversations`, `ReceptionListReceptionistConversations`, `ReceptionGetConversation` and `ReceptionGetConversationRecording`. Each has a `WithResponse` variant on `ClientWithResponses`, plus `Params`, `Response`, `New...Request` and `Parse...Response` identifiers.
- Added these methods to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.
- Added the types `ReceptionConversation`, `ReceptionConversationDetail`, `ReceptionConversationsPage`, `ReceptionConversationAnalysis`, `ReceptionConversationCallerMessage`, `ReceptionConversationKnowledgeGap`, `ReceptionConversationUsage` and `ReceptionTranscriptTurn`, with enums for direction, status, `ReceptionKnowledgeGapStatus`, `ReceptionTranscriptRole` and `ReceptionUsageState`.
- Added `PriorityIntent` with `PriorityIntentNormal`, `PriorityIntentUrgent` and `PriorityIntentEmergency`.
- Added `DependentEnvironmentVariableIdentifier` and the `EnvironmentVariables` field on `AuthConnectionDependencies`.
- Added the `AddBlockedReason` field on `LibraryVoiceResponseModel`, with `LibraryVoiceResponseModelAddBlockedReasonCustomRatesDisabledByWorkspace`.
- Added the `Name` field on `ConversationHistoryEvaluationCriteriaResultCommonModel` and the `Labels` field on `PatchAgentIssueRequestModel`.
- Added `EndProcedureToolErrorStatusNotActive`.

## v0.29.0, 2026-12-18

- Removed `CreateRealtimeConversationGroupRequestModel`, `UpdateRealtimeConversationGroupRequestModel`, `RealtimeConversationGroupResponseModel`, `RealtimeConversationGroupsResponseModel` and `RealtimeConversationGroupSharingSummary` with its `EveryoneRole` enum and constants. Use the new `ConversationGroup*` types instead.
- Added `CreateConversationGroupRequestModel`, `UpdateConversationGroupRequestModel`, `ConversationGroupResponseModel`, `ConversationGroupsResponseModel` and `ConversationGroupSharingSummary` with its `EveryoneRole` enum.
- Changed `DataCollectionResultCommonModel.JsonSchema` from `*LiteralJsonSchemaProperty` to `*DataCollectionJsonSchemaProperty`. Added that type with its `Type0`, `Type1` and constant value variants.
- Added the branch revert endpoint: `RevertBranchRoute`, `RevertBranchRouteWithBody`, the `WithResponse` variants, `RevertBranchRouteParams`, `RevertBranchRouteJSONRequestBody` and the request and response parsers. These methods were also added to `ClientInterface` and `ClientWithResponsesInterface`, so custom implementations of those interfaces must add them.
- Added `UpdateMTLSAuthRequest` and `UpdateMTLSAuthRequestAuthType`, with `AsUpdateMTLSAuthRequest`, `FromUpdateMTLSAuthRequest` and `MergeUpdateMTLSAuthRequest` on `UpdateAuthConnectionJSONBody`.
- Added the `RegenerateOutdated` field to `ConvertChapterEndpointParams` and `ConvertProjectEndpointParams`.
- Added `LipsyncResponseStatusRejected`.

## v0.28.2, 2026-12-17

- Regenerated the generated code (1 file changed, 1079 insertions(+), 107 deletions(-)).
- `(*Client).DubbingTargetTranscriptRegenerate`: changed from func(context.Context, string, string, *DubbingTargetTranscriptRegenerateParams, DubbingTargetTranscriptRegenerateJSONRequestBody, ...RequestEditorFn) (*net/http.Response, error) to func(context.Context, string, string, *DubbingTargetTranscriptRegenerateParams, DubbingTargetTranscriptRegenerateJSONRequestBody, ...RequestEditorFn) (*net/http.Response, error).
- `(*ClientWithResponses).DubbingTargetTranscriptRegenerateWithResponse`: changed from func(context.Context, string, string, *DubbingTargetTranscriptRegenerateParams, DubbingTargetTranscriptRegenerateJSONRequestBody, ...RequestEditorFn) (*DubbingTargetTranscriptRegenerateResponse, error) to func(context.Context, string, string, *DubbingTargetTranscriptRegenerateParams, DubbingTargetTranscriptRegenerateJSONRequestBody, ...RequestEditorFn) (*DubbingTargetTranscriptRegenerateResponse, error).
- `(*SMBToolConfig_Params).FromListGroupSessionsParams`: removed.
- `(*SMBToolConfig_Params).MergeListGroupSessionsParams`: removed.
- `BodyRegenerateDubbingTargetV1DubbingProjectProjectIdLanguageLanguageIdTranscriptRegeneratePost`: changed from map[string]interface{} to BodyRegenerateDubbingTargetV1DubbingProjectProjectIdLanguageLanguageIdTranscriptRegeneratePost.
- `ClientInterface.DubbingLipsyncCreateWithBody`: added.
- `ClientInterface.DubbingLipsyncDelete`: added.
- `ClientInterface.DubbingLipsyncGet`: added.
- `ClientInterface.DubbingTargetTranscriptRegenerate`: changed from func(context.Context, string, string, *DubbingTargetTranscriptRegenerateParams, DubbingTargetTranscriptRegenerateJSONRequestBody, ...RequestEditorFn) (*net/http.Response, error) to func(context.Context, string, string, *DubbingTargetTranscriptRegenerateParams, DubbingTargetTranscriptRegenerateJSONRequestBody, ...RequestEditorFn) (*net/http.Response, error).
- `ClientWithResponsesInterface.DubbingLipsyncCreateWithBodyWithResponse`: added.
- `ClientWithResponsesInterface.DubbingLipsyncDeleteWithResponse`: added.
- `ClientWithResponsesInterface.DubbingLipsyncGetWithResponse`: added.
- `ClientWithResponsesInterface.DubbingTargetTranscriptRegenerateWithResponse`: changed from func(context.Context, string, string, *DubbingTargetTranscriptRegenerateParams, DubbingTargetTranscriptRegenerateJSONRequestBody, ...RequestEditorFn) (*DubbingTargetTranscriptRegenerateResponse, error) to func(context.Context, string, string, *DubbingTargetTranscriptRegenerateParams, DubbingTargetTranscriptRegenerateJSONRequestBody, ...RequestEditorFn) (*DubbingTargetTranscriptRegenerateResponse, error).
- `DubbingTargetTranscriptRegenerateJSONRequestBody`: changed from map[string]interface{} to BodyRegenerateDubbingTargetV1DubbingProjectProjectIdLanguageLanguageIdTranscriptRegeneratePost.
- `ListGroupSessionsParams`: removed.
- `ListGroupSessionsParamsSmbToolType`: removed.
- `ListGroupSessionsParamsSmbToolTypeListGroupSessions`: removed.
- `NewDubbingTargetTranscriptRegenerateRequest`: changed from func(string, string, string, *DubbingTargetTranscriptRegenerateParams, DubbingTargetTranscriptRegenerateJSONRequestBody) (*net/http.Request, error) to func(string, string, string, *DubbingTargetTranscriptRegenerateParams, DubbingTargetTranscriptRegenerateJSONRequestBody) (*net/http.Request, error).
- `SMBToolConfig_Params.AsListGroupSessionsParams`: removed.
- `(*Client).DubbingLipsyncCreateWithBody`: added.
- `(*Client).DubbingLipsyncDelete`: added.
- `(*Client).DubbingLipsyncGet`: added.
- `(*ClientWithResponses).DubbingLipsyncCreateWithBodyWithResponse`: added.
- `(*ClientWithResponses).DubbingLipsyncDeleteWithResponse`: added.
- `(*ClientWithResponses).DubbingLipsyncGetWithResponse`: added.
- `(*CreateAuthConnection200JSONResponseBody).FromOAuth2PasswordGrantResponse`: added.
- `(*CreateAuthConnection200JSONResponseBody).MergeOAuth2PasswordGrantResponse`: added.
- `(*ListAuthConnectionsResponse_AuthConnections_Item).FromOAuth2PasswordGrantResponse`: added.
- `(*ListAuthConnectionsResponse_AuthConnections_Item).MergeOAuth2PasswordGrantResponse`: added.
- `(*UpdateAuthConnection200JSONResponseBody).FromOAuth2PasswordGrantResponse`: added.

## v0.28.1, 2026-12-16

- Adds the `CampaignConversationTypeInbound` value, accepted by `CampaignConversationType.Valid`.
- Adds `Campaign` (`*BatchCallingCampaignInformation`) to `ConversationHistoryMetadataCommonModel`.
- Adds `IncludeBranches` to `GetToolDependentAgentsRouteParams`. `NewGetToolDependentAgentsRouteRequest` sends it as the `include_branches` query parameter. Set it to false for a faster response when only the agents are needed.

## v0.28.0, 2026-12-15

- Breaking: `CreateTicketRequest.Requester` is now an optional inline struct pointer. The `CreateTicketRequest_Requester` union type is removed, along with its `As`, `From`, `Merge`, `Discriminator`, `ValueByDiscriminator`, `MarshalJSON` and `UnmarshalJSON` methods.
- Breaking: `GetTicketResponse.Requester` and `TicketListItemResponse.Requester` are now `*TicketRequesterResponse`, and `TicketEventRequesterAuthorResponse.Id` is now `*string`.
- Adds `TicketEventThirdPartyAuthorResponse`, `TicketEventThirdPartyAuthorResponseType` and the `TicketEventThirdPartyAuthorResponseTypeThirdParty` value. Each ticket event `_Author` union gets `AsTicketEventThirdPartyAuthorResponse`, `FromTicketEventThirdPartyAuthorResponse` and `MergeTicketEventThirdPartyAuthorResponse`.
- Adds the `dubbing_v2.5` model as `BodyCreateDubbingProjectV1DubbingProjectPostModelId0DubbingV25`. It is now the default dubbing model.
- Adds `VoiceDesignRequestModelModelIdElevenTtvV4`, the `VoiceRemixRequestModelModelId` type with `VoiceRemixRequestModelModelIdElevenTtvV3` and `VoiceRemixRequestModelModelIdElevenTtvV4`, and the `ModelId` field on `VoiceRemixRequestModel`.
- Adds `FinetuneId` and `FinetuneStrength` to `BodyVideoToMusicV1MusicVideoToMusicPost`.
- Adds `Metadata` to `ResellerWorkspaceUsage` and `ReceptionResellerWorkspaceBillingPeriods`, and `Model` to `ResellerLLMTokenUsage`.
- Adds `FollowUpToolId` to `VoicemailDetectionToolConfig`.

## v0.27.3, 2026-12-13

- Updates the docs for `RemoveProcedureRoute` and `RemoveProcedureRouteWithResponse` on `Client`, `ClientWithResponses`, `ClientInterface` and `ClientWithResponsesInterface`. The call is rejected if a procedure that stays on the branch still references a removed one.

## v0.27.2, 2026-12-12

- Adds the guardrail types `HumanVoiceGuardrail` and `SyntheticVoiceGuardrail`, the `HumanVoice` and `SyntheticVoice` fields on `GuardrailsV1Input` and `GuardrailsV1Output`, and the `GuardrailTypeHumanVoice` and `GuardrailTypeSyntheticVoice` values, accepted by `Valid`.
- Adds `GainDb` to `SupportedVoice`, `TTSConversationalConfigInput`, `TTSConversationalConfigOutput`, `TTSConversationalConfigOverride`, `TTSConversationalConfigOverrideConfig`, `TTSConversationalConfigWorkflowOverrideInput` and `TTSConversationalConfigWorkflowOverrideOutput`.
- Adds `SkipIfMissing` to `AllowedValues`. When true, the guard applies only if the dynamic variable is set.
- Adds `Priority` to `BodyCreateDubbingProjectV1DubbingProjectPost`, a queue priority from 0 to 9.
- Updates the docs for `AllowedValues.DynamicVariable`: it can now resolve to a single value as well as a list.

## v0.27.1, 2026-12-11

- Adds reseller usage and billing period methods on `Client`: `SmbGetResellerWorkspaceUsage`, `SmbListResellerWorkspacesUsage`, `SmbGetResellerWorkspaceBillingPeriods` and `SmbListResellerWorkspacesBillingPeriods`. Each has a `WithResponse` variant on `ClientWithResponses`, plus `Params`, `Response`, `New...Request` and `Parse...Response` identifiers. They are also added to `ClientInterface` and `ClientWithResponsesInterface`.
- Adds the usage types `ResellerWorkspaceUsage`, `ResellerWorkspacesUsageResponse`, `ResellerChannelUsage`, `ResellerChannelPoolAllowance`, `ResellerChannelPoolCounter`, `ResellerLLMTokenUsage`, `ResellerPeriodCounters`, `ResellerPeriodTier` and `ResellerReceptionistUsage`, and the billing types `ReceptionResellerBillingPeriod`, `ReceptionResellerWorkspaceBillingPeriods`, `ReceptionResellerWorkspacesBillingPeriodsResponse`, `ReceptionGrantReason` and `LLMChargeType`.
- Adds voice changer fields `VoiceChangerMode`, `TargetAccent`, `AccentStrength`, `CadenceStrength`, `MelodyStrength` and `PitchShiftSemitones` to `BodyVoiceChangerV1VoiceChangerVoiceIdPost` and `BodyVoiceChangerStreamingV1VoiceChangerVoiceIdStreamPost`, with their `VoiceChangerMode` and `TargetAccent` enums.
- Adds `PostCallWebhooks` to `ConversationHistoryMetadataCommonModel`, with `PostCallWebhookDelivery` and the `PostCallWebhookDeliveryStatus` and `PostCallWebhookDeliveryReason` enums.
- Adds `UpstreamAuth` to `SpeechEngineResponse`, with `SpeechEngineUpstreamAuthConfig` and `SpeechEnginePublicJwk`.
- Adds `IncludeSourceUrls` to `RagConfigInput`, `RagConfigOutput`, `RagConfigWorkflowOverrideInput` and `RagConfigWorkflowOverrideOutput`.
- Adds `Language` to `ConversationTurnMetrics`.
- Adds six `AuditActivityName` values for ElevenAI account creation and meeting publishing, sharing and access changes, such as `AuditActivityNameElevenAIMeetingPublished`.
- Raises the Go toolchain from 1.26.11 to 1.26.12 in `go.mod` and `Dockerfile.dev`, so a build needs Go 1.26.12 or newer.

## v0.27.0, 2026-12-10

- Breaking: removes `DeleteTicket` from `Client` and `ClientInterface`, `DeleteTicketWithResponse` from `ClientWithResponses` and `ClientWithResponsesInterface`, and the `DeleteTicketParams`, `DeleteTicketResponse`, `NewDeleteTicketRequest` and `ParseDeleteTicketResponse` identifiers.
- Adds `SmbResellerSoftDeleteWorkspace` and `SmbResellerSoftDeleteWorkspaceWithResponse`, with `SmbResellerSoftDeleteWorkspaceParams`, `SmbResellerSoftDeleteWorkspaceResponse`, `NewSmbResellerSoftDeleteWorkspaceRequest`, `ParseSmbResellerSoftDeleteWorkspaceResponse` and `ResellerWorkspaceSoftDeleteResponse`. It calls `DELETE /v1/reception/reseller/workspaces/{workspace_id}`.
- Adds `TicketArchivedEventResponse` and `TicketArchivedEventResponseType`, with `AsTicketArchivedEventResponse`, `FromTicketArchivedEventResponse` and `MergeTicketArchivedEventResponse` on `GetTicketResponse_Events_Item`.
- Adds `LitePayload` to `ConvAIWebhooks`.
- Adds `AgentPhoneNumber` and `UserPhoneNumber` to `ConversationSummaryResponseModel`.
- Adds `TemplateId` to `ReceptionProvisionResellerWorkspaceRequest`.

## v0.26.1, 2026-12-09

- Adds `ChannelPool` and `UsageChannel` (`UsageChannelChatMessage`, `UsageChannelHumanFirst`, `UsageChannelPhone`, `UsageChannelWebVoice`, accepted by `Valid`), and `ChannelPools` on `ResellerTierEconomics`. It is empty when the tier has included minutes.
- Adds `Entries` to `KnowledgeBaseToolResultModel`, a list of `KnowledgeBaseToolResultModel_Entries_Item` that holds `KnowledgeBaseChunkEntry` or `KnowledgeBaseDocumentEntry` values, with the `KnowledgeBaseChunkEntryType` and `KnowledgeBaseDocumentEntryType` enums.
- Adds `PreToolSpeech` to `SubagentConfigInput` and `SubagentConfigOutput`, with the `SubagentConfigInputPreToolSpeech` and `SubagentConfigOutputPreToolSpeech` enums (`Force` and `Off` values).
- Adds `AudioAsUrl` to `ConvAIWebhooks`, which sends post-call audio as a download link instead of base64.
- Updates doc comments on `ResellerTierEconomics.IncludedMinutesPerMonth`, `ResellerTierEconomics.OveragePricePerMinuteUsd` and `SubmitCampaignRequest.Variant`.

## v0.26.0, 2026-12-08

- Breaking: `Label` changed from `string` to `*string` on `WorkflowOverrideAgentNodeModelInput`, `WorkflowOverrideAgentNodeModelOutput`, `WorkflowSayNodeModelInput`, `WorkflowSayNodeModelOutput`, `WorkflowUpdateStateNodeModelInput` and `WorkflowUpdateStateNodeModelOutput`.
- Adds optional `Label` to `WorkflowEndNodeModel`, `WorkflowPhoneNumberNodeModel`, `WorkflowStandaloneAgentNodeModel`, `WorkflowStartNodeModel`, `WorkflowStartProcedureNodeModel` and `WorkflowToolNodeModel`, each in `Input` and `Output` forms.
- Adds reseller email methods on `Client`: `SmbGetResellerEmailBranding`, `SmbUpdateResellerEmailBranding`, `SmbGetResellerWelcomeEmail`, `SmbUpdateResellerWelcomeEmail` and `SmbResetResellerWelcomeEmail`, with `WithBody` variants, `WithResponse` methods on `ClientWithResponses`, and the params, request, response and parse types.
- Adds the new methods to `ClientInterface` and `ClientWithResponsesInterface`. Custom implementations, such as mocks, must add them.
- Adds models `ResellerEmailBranding`, `ResellerEmailBrandingUpdate`, `ResellerWelcomeCopy`, `ResellerWelcomeCopyRequest`, `ResellerWelcomeEmailResponse` and `WelcomeEmailPreview`, with `en` and `pt-br` language enums.
- Adds SMB tool params `AnswerKnowledgeGapParams`, `ListKnowledgeGapsParams`, `ListNewActivityParams` and `MarkActivityReadParams`, with the matching `From`, `Merge` and `As` methods on `SMBToolConfig_Params`.
- Adds `PlaceholderBlock`, `TextBlock` and `BookingDetailRow`.
- Adds `UpdatedAtUnix` to `AgentRule`, `ReceptionProcedure`, `ReceptionProcedureResponse` and `ReceptionTransferRule`.
- Adds `BusinessCountry` and `Language` to `ReceptionProvisionResellerWorkspaceRequest`, `ResponseTimeoutSecs` to `OpenAIFunctionTool`, and `LauncherAccent`, `LauncherAccentActive`, `LauncherAccentHover` and `LauncherAccentPrimary` to `WidgetStyles`.

## v0.25.0, 2026-12-06

- Breaking: the agent conversation ticket API is now the agent issue API. Removed `AgentConversationTicketPriority`, `AgentConversationTicketSortBy`, `AgentConversationTicketSource` and `AgentConversationTicketStatus` with their constants. Removed `AgentConversationTicketResponseModel`, `CreateAgentConversationTicketRequestModel`, `CreateManualTicketRequestModel`, `PatchAgentConversationTicketRequestModel`, `AddTicketCommentRequestModel`, `MergeAgentConversationTicketsRequestModel`, `TicketCommentResponseModel`, `TicketPriorityChangeResponseModel`, `TicketStatusChangeResponseModel`, `TicketSearchMatchField` (with constants) and `TicketSearchMatchResponseModel`.
- Breaking: `MergeAgentConversationTicketsRequestModel.SourceTicketIds` changed from `[]string` to `*[]string`.
- Adds issue models: `AgentIssueResponseModel`, `AgentIssuePriority`, `AgentIssueSortBy`, `AgentIssueSource`, `AgentIssueStatus`, `CreateAgentIssueRequestModel`, `CreateManualIssueRequestModel`, `PatchAgentIssueRequestModel`, `AddIssueCommentRequestModel`, `MergeAgentIssuesRequestModel`, `GetAgentIssuesPageResponseModel`, `IssueCommentResponseModel`, `IssuePriorityChangeResponseModel`, `IssueStatusChangeResponseModel`, `IssueSearchMatchField` and `IssueSearchMatchResponseModel`.
- Adds issue methods on `Client`: `CreateAgentIssueRoute`, `CreateManualAgentIssueRoute`, `ListAgentIssuesRoute`, `ListWorkspaceAgentIssuesRoute`, `GetAgentIssueRoute`, `UpdateAgentIssueRoute`, `DeleteAgentIssueRoute`, `MergeAgentIssuesRoute`, `AddAgentIssueCommentRoute`, `AddAgentIssueTurnCommentRoute` and `GetAgentIssueAssignableUsersRoute`, with `WithBody` variants, `WithResponse` methods on `ClientWithResponses`, and the params, request, response and parse types.
- Adds the new methods to `ClientInterface` and `ClientWithResponsesInterface`. Custom implementations, such as mocks, must add them.
- Adds `MergedIntoIssueId` to `ListAgentConversationTicketsRouteParams` and `ListWorkspaceConversationTicketsRouteParams`, `IssueId` to `BodyCreateAMergeProposalV1ConvaiAgentsAgentIdMergeProposalsPost`, and `SourceIssueIds` to `MergeAgentConversationTicketsRequestModel`.
- Adds `IncludeEnvelope` to `ConvAIWebhooks`, `IncludePicture` to `GetUserInfoParams`, and `Email` and `Picture` to `UserResponseModel`.
- Adds `StartCollapsed` to `WidgetConfigInput`, `WidgetConfigOutput` and `WidgetConfigResponseModel`, with the `WidgetStartCollapsed` enum.

## v0.24.2, 2026-12-05

- Adds the optional `Files` field (`*[]FileContentPart`) on `ClientToolResultItem`, for files such as images that a client tool returns, up to 5.
- Updates the doc comments on `DubbingLanguageOutputs.LosslessAudio` and `DubbingLanguageOutputs.Subtitles`: signed URLs are valid for at least one hour.

## v0.24.1, 2026-12-04

- Adds reseller bulk operations: `SmbResellerCreateBulkOperation`, `SmbResellerGetBulkOperation` and `SmbResellerListBulkOperations` on `Client`, with `SmbResellerCreateBulkOperationWithBody`. Adds the matching `WithResponse` methods on `ClientWithResponses`, and the params, request, response and parse types.
- Adds the bulk operation models `CreateBulkOperationRequest`, `BulkOperationResponse`, `BulkOperationSummary`, `BulkOperationsResponse`, `BulkOperationRowResponse`, `BulkOperationCounts` and `BulkOperationError`, and the `BulkOperationStatus` and `BulkRowStatus` enums, both accepted by `Valid`.
- Adds reseller workspace team methods on `Client`: `SmbResellerGetWorkspaceTeam`, `SmbResellerInviteWorkspaceMember`, `SmbResellerRemoveWorkspaceMember`, `SmbResellerResendWorkspaceInvite` and `SmbResellerRevokeWorkspaceInvite`, with `WithBody` variants and `WithResponse` methods on `ClientWithResponses`.
- Adds `ReceptionResellerWorkspaceTeamResponse`, `BodySmbResellerResendWorkspaceInvite` and `BodySmbResellerRevokeWorkspaceInvite`.
- Adds the `get_conversation_details` SMB tool: `GetConversationDetailsParams`, `GetConversationDetailsParamsSmbToolType`, and `As`, `From` and `Merge` methods on `SMBToolConfig_Params`.
- Adds `LauncherBase`, `LauncherBaseActive`, `LauncherBaseBorder`, `LauncherBaseHover`, `LauncherBasePrimary` and `LauncherBaseSubtle` to `WidgetStyles`.
- Adds the new methods to `ClientInterface` and `ClientWithResponsesInterface`. Custom implementations, such as mocks, must add them.

## v0.24.0, 2026-12-03

- Breaking: `DubbingTargetTranscriptRegenerate` now takes a JSON body. `Client.DubbingTargetTranscriptRegenerate`, `ClientWithResponses.DubbingTargetTranscriptRegenerateWithResponse` and `NewDubbingTargetTranscriptRegenerateRequest` gain a `DubbingTargetTranscriptRegenerateJSONRequestBody` argument, and the matching `ClientInterface` and `ClientWithResponsesInterface` methods change the same way. Callers must pass the body.
- Adds `DubbingTargetTranscriptRegenerateWithBody` on `Client`, `DubbingTargetTranscriptRegenerateWithBodyWithResponse` on `ClientWithResponses` and `NewDubbingTargetTranscriptRegenerateRequestWithBody`. Adds the `BodyRegenerateDubbingTargetV1DubbingProjectProjectIdLanguageLanguageIdTranscriptRegeneratePost` body type. Custom implementations of the client interfaces, such as mocks, must update.
- Adds `AgentResponseMetadataStreamedEvent`, `AgentToolResponseFullPayloadStreamedEvent`, `ContextUsageClientEvent` and `MCPToolCallClientEvent`, with their data, type and state enums, and the `As`, `From` and `Merge` methods for each on `StreamEnvelope_Event`.
- Adds the `update_state` system tool: `UpdateStateToolConfigInput`, `UpdateStateToolConfigOutput`, the success and error result models, and an `UpdateState` field on `BuiltInToolsInput`, `BuiltInToolsOutput`, `BuiltInToolsWorkflowOverrideInput` and `BuiltInToolsWorkflowOverrideOutput`. Adds `As`, `From` and `Merge` methods on `SystemToolConfigInput_Params` and `SystemToolConfigOutput_Params`.
- Adds `Async` to `BodyHandleAnOutboundCallViaSIPTrunkV1ConvaiSipTrunkOutboundCallPost` and `ConversationId` to `ListWorkspaceConversationTicketsRouteParams`.

## v0.23.2, 2026-12-02

- Adds `GetWorkspaceMemberUsageLimit` and `UpdateWorkspaceGroupUsageLimit` on `Client`, with `UpdateWorkspaceGroupUsageLimitWithBody`. Adds `GetWorkspaceMemberUsageLimitWithResponse`, `UpdateWorkspaceGroupUsageLimitWithResponse` and `UpdateWorkspaceGroupUsageLimitWithBodyWithResponse` on `ClientWithResponses`.
- Adds the params, request, response and parse types for the new operations, including `GetWorkspaceMemberUsageLimitParams`, `UpdateWorkspaceGroupUsageLimitParams`, `UpdateWorkspaceGroupUsageLimitJSONRequestBody`, `GetMemberUsageLimitResponseModel`, `UpdateWorkspaceGroupUsageLimitRequestModel` and `UpdateWorkspaceGroupUsageLimitResponseModel`.
- Adds the `WorkspaceGroupPermissionUsageLimitsManage` enum value.
- Adds `GPTImage26FlareRequest` and `GPTImage26SunburstRequest`, with their aspect ratio, background, model ID, quality and resolution enums, and the `As`, `From` and `Merge` methods for both on `ImageGenerationRequest`.
- Adds `ConversationInitiationSourceDotnetSdk`, `ConversationInitiationSourceGoSdk`, `ConversationInitiationSourceJavaSdk`, `ConversationInitiationSourcePhpSdk`, `ConversationInitiationSourceRubySdk` and `ConversationInitiationSourceRustSdk`, accepted by `Valid`.
- Adds `IncludeRationale` to `CustomGuardrailConfig` and `CanDelete` to `ProvisionResellerWorkspaceResponse` and `ResellerWorkspaceSummary`.
- Adds the new methods to the `ClientInterface` and `ClientWithResponsesInterface` interfaces. Custom implementations of these interfaces, such as mocks, must add them.
- Updates doc comments for the workspace member usage limit operation and the template array output fields.

## v0.23.1, 2026-12-01

- Adds `BaseBranchId` to `AgentBranchSummary`.
- Adds `InferSpeakerNames` to `BodySpeechToTextV1SpeechToTextPost` and `SpeakerNames` to `SpeechToTextChunkResponseModel`.
- Adds `MaxDurationWarningSeconds` to `ConversationConfigInput` and `ConversationConfigOutput`.
- Adds `Background` to `GPTImage25FlareRequest` and `GPTImage25SunburstRequest`, with the `GPTImage25FlareRequestBackground` and `GPTImage25SunburstRequestBackground` enums (`Auto`, `Opaque` and `Transparent` values).
- Adds the `CampaignStatusDraft` enum value.
- Adds the `SlackPlatformMetadata` type, the `SlackPlatformMetadataConversationInitiationSource` enum and its `SlackPlatformMetadataConversationInitiationSourceSlackIntegration` value.
- Updates doc comments for the agent branch sync fields, the area codes field and the add campaign leads operation.

## v0.23.0, 2026-11-29

- Changes `Type` on `ProcedureAtVersionResponseModel`, `ProcedureDraftResponseModel`, `ProcedureListItemResponseModel` and `ProcedureRefResponseModel` from `*ProcedureType` to `ProcedureType`. The field is now required in JSON (no `omitempty`). Code that sets or dereferences the pointer must change.

## v0.22.2, 2026-11-28

- Adds `AddCampaignLeads` and `AddCampaignLeadsWithBody` on `Client`, and `AddCampaignLeadsWithResponse` and `AddCampaignLeadsWithBodyWithResponse` on `ClientWithResponses`, for POST /v1/convai/outbound-campaigns/campaigns/{campaign_id}/leads. Adds `AddCampaignLeadsParams`, `AddCampaignLeadsJSONRequestBody`, `AddCampaignLeadsResponse`, `NewAddCampaignLeadsRequest`, `NewAddCampaignLeadsRequestWithBody` and `ParseAddCampaignLeadsResponse`.
- Adds the `AddLeadsRequest` and `AddLeadsResponse` types for the new operation.
- Adds `ConferenceTransferSipCallId` to `ConversationHistorySIPTrunkingPhoneCallModel`, `TransferToNumberResultErrorModel` and `TransferToNumberResultSipSuccessModel`.
- Adds `SubscriptionPriceUsd` to `ResellerWorkspaceSubscription`.
- Adds the new methods to the `ClientInterface` and `ClientWithResponsesInterface` interfaces. Custom implementations of these interfaces, such as mocks, must add them.

## v0.22.1, 2026-11-27

- Adds user memory operations on `Client` and `ClientWithResponses`: `ExportUserMemoryRoute`, `EraseUserMemoryRoute`, `DeleteUserMemoryFactRoute`, `DeleteUserMemoryEntityRoute` and `FindAgentsUserByIdentityRoute`, with the `WithBody` and `WithResponse` variants, params, request, response and parse types.
- Adds `UserMemory` to `GetConvAISettingsResponseModel`, `PatchConvAISettingsRequest`, `PrivacyConfigInput` and `PrivacyConfigOutput`, with `UserMemorySettingsInput`, `UserMemorySettingsOutput`, `WorkspaceUserMemorySettings` and the `UserMemoryScale` enum.
- Adds `UpdateProcedureVisibilityRoute` and `UpdateProcedureVisibilityRouteWithBody`, and a `Visibility` field on `CreateProcedureRequestModel` and the procedure response models.
- Adds `SmbGetPronunciationRules` and `SmbSetPronunciationRules` (with `WithBody` and `WithResponse` variants), plus `ReceptionPronunciationRule`, `ReceptionPronunciationRulesResponse` and `ReceptionSetPronunciationRulesRequest`.
- Adds `Search` and `Sort` to `SmbListResellerWorkspacesParams`, the `ResellerWorkspaceSort` enum, `Total` on `ResellerWorkspacesResponse` and `OwnerEmail` on `ResellerWorkspaceSummary` and `ProvisionResellerWorkspaceResponse`.
- Adds `CreatifyAurora2Request` and its `AsCreatifyAurora2Request`, `FromCreatifyAurora2Request` and `MergeCreatifyAurora2Request` methods on `VideoGenerationRequest`.
- Adds `CustomSipHeaders` to `SIPColdConferenceTransferConfigInput` and `SIPColdConferenceTransferConfigOutput`.
- Adds enum values `ClientEventAgentSpeaker`, `ConversationInitiationSourceWebsocketApi` and `ExternalSyncProviderSharepoint`, accepted by `Valid`. Adds the `IdentityVerificationMethod` enum and the `IdentityPolicyInput`, `IdentityPolicyOutput` and `IdentityPolicyRule` types.
- Adds methods to the `ClientInterface` and `ClientWithResponsesInterface` interfaces for every new operation. Custom implementations of these interfaces, such as mocks, must add them.

## v0.22.0, 2026-11-26

- Adds a ticketing API on `Client` and `ClientWithResponses`: `ListTickets`, `CreateTicket`, `GetTicket`, `UpdateTicket`, `DeleteTicket` and `CreateTicketMessage`, each with the `WithBody` and `WithResponse` variants where the spec has a body, plus the matching params, request, response and parse types.
- Adds ticket tag and SLA policy operations: `ListTicketTags`, `CreateTicketTag`, `UpdateTicketTag`, `ListTicketSlaPolicies`, `CreateTicketSlaPolicy`, `GetTicketSlaPolicy` and `UpdateTicketSlaPolicy`. Adds the `SLAMetric` enum with `SLAMetricFirstResponse`, `SLAMetricNextResponse` and `SLAMetricResolution`.
- Adds `ListRequesters` and `SyncSlackRequesters` (with `SyncSlackRequestersRequest` and `SyncSlackRequestersResponse`) for ticket requesters.
- Adds `StopConversationTurnRoute` and `StopConversationTurnRouteWithBody`, with `StopConversationTurnRouteParams` and `StopConversationTurnRouteJSONRequestBody`.
- Adds `AgentOutputStatusInterrupted` to `AgentOutputStatus` and accepts it in `Valid`.
- Adds say and update-state workflow nodes: `AsWorkflowSayNodeModelInput`, `FromWorkflowSayNodeModelInput`, `MergeWorkflowSayNodeModelInput`, `AsWorkflowUpdateStateNodeModelInput` and the matching `Output` and `Merge` variants on the workflow node union types.
- Adds the ticket event, assignee and author response types such as `TicketCreatedEventResponse`, `TicketMessageEventResponse` and `TicketListItemResponse`.
- Adds methods to the `ClientInterface` and `ClientWithResponsesInterface` interfaces for every new operation. Custom implementations of these interfaces, such as mocks, must add them.

## v0.21.0, 2026-11-25

- Breaking: renames the rebase operation from `RebaseBranchOntoMain` to `RebaseBranchRoute`. The endpoint is unchanged. The old `(*Client).RebaseBranchOntoMain`, `RebaseBranchOntoMainWithBody`, `(*ClientWithResponses).RebaseBranchOntoMainWithResponse`, `RebaseBranchOntoMainWithBodyWithResponse`, `NewRebaseBranchOntoMainRequest`, `NewRebaseBranchOntoMainRequestWithBody`, `ParseRebaseBranchOntoMainResponse`, `RebaseBranchOntoMainParams`, `RebaseBranchOntoMainJSONRequestBody` and `RebaseBranchOntoMainResponse` are removed. Use the matching `RebaseBranchRoute` names.
- Adds `SmbResellerUpdateWorkspace` and `SmbResellerUpdateWorkspaceWithBody` on `Client` and `ClientWithResponses`, with `SmbResellerUpdateWorkspaceParams`, `SmbResellerUpdateWorkspaceJSONRequestBody`, `SmbResellerUpdateWorkspaceResponse` and the new `UpdateResellerWorkspaceRequest`. They send PATCH to `/v1/reception/reseller/workspaces/{workspace_id}`.
- Adds `Metadata` (`*map[string]string`) to `ReceptionProvisionResellerWorkspaceRequest`, `ProvisionResellerWorkspaceResponse` and `ResellerWorkspaceSummary`. On update it replaces the whole map, and `{}` clears it.
- Adds `SyncBranchId` to `BodyUpdateAgentBranchV1ConvaiAgentsAgentIdBranchesBranchIdPatch` to keep a branch in sync with a branch other than main. Adds `BranchId` to `BranchSyncStatus`.
- Adds 17 text fields to `WidgetTextContents`, including `EndChat`, `EndCallConfirm`, `CarouselNext`, `CarouselPrevious`, `ExpandWidget`, `CollapseWidget`, `NewMessage`, `ThinkingStatus` and `ReconnectingStatus`.
- Adds `AuditActivityNameAgentsUserDeleted` and `AuditActivityNameAgentsUserExported`, and accepts them in `Valid`.

## v0.20.2, 2026-11-24

- Adds `Sources` (`*[]GetSpeechHistoryParamsSources`) to `GetSpeechHistoryParams`. The client sends it as the `sources` query parameter and it cannot be combined with `Source`.
- Adds the `GetSpeechHistoryParamsSources` string enum with `GetSpeechHistoryParamsSourcesFlows`, `GetSpeechHistoryParamsSourcesSTS` and `GetSpeechHistoryParamsSourcesTTS`, and a `Valid` method.
- Adds `ChargeCustomer` to `ReceptionProvisionResellerWorkspaceRequest`, `ProvisionResellerWorkspaceResponse` and `ResellerWorkspaceSummary`. It bills the workspace's own customer instead of the reseller, and is only for resellers on standard billing.
- Adds `OutputTotalReasoningPortion` to `LLMInputOutputTokensUsage`. It is the part of `OutputTotal` spent on reasoning and is already charged in `OutputTotal`.
- Documents that the `Search` field of `ListCampaignsParams` also matches a campaign ID exactly.

## v0.20.1, 2026-11-22

- Adds the `Currency` field to `ResellerTierResponse`, typed as the new `ResellerTierResponseCurrency` string enum.
- Adds 50 currency constants such as `ResellerTierResponseCurrencyUSD`, `ResellerTierResponseCurrencyEUR` and `ResellerTierResponseCurrencyZAR`, and a `Valid` method on `ResellerTierResponseCurrency`.

## v0.20.0, 2026-11-21

- Breaking: removes `LLMArrayJsonSchemaPropertyInput` and `LLMArrayJsonSchemaPropertyOutput`, with their `_Items` unions and `Type` enums (`LLMArrayJsonSchemaPropertyInputTypeArray`, `LLMArrayJsonSchemaPropertyOutputTypeArray`).
- Breaking: removes `LLMObjectJsonSchemaPropertyInput` and `LLMObjectJsonSchemaPropertyOutput`, with their `_Properties_AdditionalProperties` unions and `Type` enums (`LLMObjectJsonSchemaPropertyInputTypeObject`, `LLMObjectJsonSchemaPropertyOutputTypeObject`).
- Breaking: removes `LLMAnyOfJsonSchemaPropertyInput` and `LLMAnyOfJsonSchemaPropertyOutput`.
- Adds `AnyOfJsonSchemaPropertyInput` and `AnyOfJsonSchemaPropertyOutput` (`AnyOf`, `Description`, `Discriminator`). The array items and object properties unions gain `AsAnyOfJsonSchemaProperty*`, `FromAnyOfJsonSchemaProperty*` and `MergeAnyOfJsonSchemaProperty*` methods.
- Adds `MtlsAuthConnection` (`*CustomLLM_MtlsAuthConnection`) to `CustomLLM`.
- Adds `Age`, `Category`, `Gender`, `IncludeCustomRates`, `IncludeLiveModerated`, `MinNoticePeriodDays`, `OwnerId` and `UseCases` to `GetSimilarLibraryVoicesParams`. The client sends them as query parameters.
- Adds `TimezoneOverride` to `LeadDetailResponse`, `LeadView` and `SubmitCampaignRecipient`.
- Adds `PauseAfterFiller` to `SoftTimeoutConfig` and `SoftTimeoutConfigWorkflowOverride`.
- Adds `ConversationInitiationSourceUnitySdk`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.19.0, 2026-11-20

- Breaking: the `IssueType` field of `AgentConversationTicketResponseModel` changes from `*AgentConversationTicketIssueType` to `any`. Upstream now marks it deprecated and always null, with issue types stored as `issue_type:<value>` labels.
- Breaking: removes the `AgentConversationTicketIssueType` type, its `Valid` method and its nine constants, from `AgentConversationTicketIssueTypeDocumentationGap` to `AgentConversationTicketIssueTypeWrongAction`.
- Breaking: removes the `IssueType` query field from `ListAgentConversationTicketsRouteParams` and `ListWorkspaceConversationTicketsRouteParams`. The client no longer sends `issue_type`.
- Breaking: `RebaseBranchOntoMainJSONRequestBody` changes from `map[string]interface{}` to the struct `BodyRebaseABranchOntoMainV1ConvaiAgentsAgentIdBranchesBranchIdRebasePost`. It has the optional `BranchTipId`, `ConflictResolutions` and `SourceTipId`. This changes the parameter type of `RebaseBranchOntoMain`, `RebaseBranchOntoMainWithResponse` and `NewRebaseBranchOntoMainRequest`.
- Adds `ConflictResolution` (`Choice`, `ConflictId`, `CustomValue`) and the `ConflictResolutionChoice` enum with `ConflictResolutionChoiceCustom`, `ConflictResolutionChoiceSource` and `ConflictResolutionChoiceTarget`.
- Adds `ConflictResolutions`, `SourceTipId` and `TargetTipId` to the branch merge request body. A merge with conflicts now needs `ConflictResolutions` unless `Force` is set.
- Adds `AcceptsCustomValue` and `Id` to `FieldConflict`.
- Adds `MergeError`, `SourceTipVersionId` and `TargetTipVersionId` to `MergePreviewResponseModel`.
- Adds `LLMGemini4Neon`.

## v0.18.0, 2026-11-19

- Breaking: `ProvisionResellerWorkspaceRequest` is renamed to `ReceptionProvisionResellerWorkspaceRequest`. `SmbResellerProvisionWorkspaceJSONRequestBody` now aliases the new name. The new type adds the optional `Vertical` (`*ReceptionVertical`).
- Breaking: `ReceptionCustomerFacingConfigOutput` and `ReceptionCustomerFacingConfigPatch` lose `DisableFirstMessageInterruptions`. They gain the optional `FirstMessageMode` (`*FirstMessageMode`) instead.
- Breaking: `ConversationConfig` and `PlatformSettings` in `AdhocAgentConfigOverrideForTestRequestModel` change from values to pointers (`*ConversationalConfigAPIModelInput`, `*AgentPlatformSettingsRequestModel`) and are now optional.
- Adds the `FirstMessageMode` enum with `FirstMessageModeInterruptible`, `FirstMessageModeRecordingNotice` and `FirstMessageModeUninterruptible`.
- Adds the `ReceptionVertical` enum with 16 constants, from `ReceptionVerticalAutoService` to `ReceptionVerticalVeterinary`.
- Adds `DateOverride` and `DateOverridePolicy`, and the `DateOverrides` field on `AgentPolicyOverrideInput`, `AgentPolicyOverrideOutput`, `CampaignPolicySnapshot`, `PolicyConfigInput` and `PolicyConfigOutput`.
- Adds the `ConfirmChangeParams` tool params type with `ConfirmChangeParamsSmbToolType`, and `AsConfirmChangeParams`, `FromConfirmChangeParams` and `MergeConfirmChangeParams` on `SMBToolConfig_Params`.
- Adds the `Environments` field to `AlertingSettings` and `AlertingSettingsResponse`.
- Adds `ASRProviderScribeV3LiveMedical`, `ConversationInitiationSourcePlainIntegration`, `LLMGpt62Astra` and `LLMGpt62Sol`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.17.0, 2026-11-18

- Breaking: the `Properties` field of `QueryParamsJsonSchemaInput` changes from `map[string]LiteralJsonSchemaProperty` to `map[string]QueryParamsJsonSchemaInput_Properties_AdditionalProperties`. `QueryParamsJsonSchemaOutput.Properties` changes the same way, to `QueryParamsJsonSchemaOutput_Properties_AdditionalProperties`. Callers must read values with `AsLiteralJsonSchemaProperty` and set them with `FromLiteralJsonSchemaProperty`.
- Adds the union types `QueryParamsJsonSchemaInput_Properties_AdditionalProperties` and `QueryParamsJsonSchemaOutput_Properties_AdditionalProperties`, with `As`, `From` and `Merge` methods for `LiteralJsonSchemaProperty` and for `QueryArrayJsonSchemaPropertyInput` or `QueryArrayJsonSchemaPropertyOutput`.
- Adds the query array property types `QueryArrayJsonSchemaPropertyInput` and `QueryArrayJsonSchemaPropertyOutput`, which describe a query parameter sent as a repeated key. They have `ConstantValue`, `Description`, `DynamicVariable`, `IsOmitted`, `Items`, `PropertyKind` (input only) and `Type`.
- Adds `QueryArrayJsonSchemaPropertyInput_Items` and `QueryArrayJsonSchemaPropertyOutput_Items`, which hold a literal, object or array schema.
- Adds the enums `QueryArrayJsonSchemaPropertyInputPropertyKind`, `QueryArrayJsonSchemaPropertyInputType` and `QueryArrayJsonSchemaPropertyOutputType`, with the constants `QueryArrayJsonSchemaPropertyInputPropertyKindArray`, `QueryArrayJsonSchemaPropertyInputPropertyKindObject`, `QueryArrayJsonSchemaPropertyInputTypeArray` and `QueryArrayJsonSchemaPropertyOutputTypeArray`.
- Adds `ASRProviderScribeV3Live`, `AuditActivityNameWorkloadIdentityFederationTokenExchange` and `LLMGemini4Hydrogen`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.16.0, 2026-11-17

- Breaking: removes the `LLMGrokBeta` constant (`"grok-beta"`) from the `LLM` enum. `LLM.Valid` now returns false for `"grok-beta"`.
- Adds the workflow node types `WorkflowStartProcedureNodeModelInput` and `WorkflowStartProcedureNodeModelOutput`, with their `...Type` enums and the `...TypeStartProcedure` constants.
- Adds `AsWorkflowStartProcedureNodeModelInput`, `FromWorkflowStartProcedureNodeModelInput` and `MergeWorkflowStartProcedureNodeModelInput` to `AgentWorkflowRequestModel_Nodes_AdditionalProperties`, and the matching `...Output` methods to `AgentWorkflowResponseModel_Nodes_AdditionalProperties`.
- Adds the optional `MaxSessionDurationSeconds` (`*int`) to `GetSingleUseTokenParams`. It closes a realtime transcription session after that many seconds.
- Adds the `AuditActivityName` constants for OAuth app authorization (`AuditActivityNameOAuthAppAuthorizationGrant`, `AuditActivityNameOAuthAppAuthorizationManagement`, `AuditActivityNameOAuthAppAuthorizationRevocation`) and workload identity federation pools and assignments (for example `AuditActivityNameWorkloadIdentityFederationPoolCreation` and `AuditActivityNameWorkloadIdentityFederationAssignmentDeletion`).
- Adds `ConfigEntityTypeCriminalRecord`, `ReceptionAgentInfoResponseCurrencyGEL` and `ReceptionUpdateAgentInfoRequestCurrencyGEL`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.15.1, 2026-11-16

- Adds the type `ConversationHistoryTranscriptToolCallIntegrationFunctionDetails` with the field `ResolvedParameters` (`map[string]string`).
- Adds `FunctionDetails` (`*ConversationHistoryTranscriptToolCallIntegrationFunctionDetails`) to `ConversationHistoryTranscriptToolCallApiIntegrationWebhookDetailsInput` and `ConversationHistoryTranscriptToolCallApiIntegrationWebhookDetailsOutput`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.15.0, 2026-11-14

- Breaking: `ClientInterface` gains `SendTestWebhookEventRoute`, `SendTestWebhookEventRouteWithBody` and `RedeliverWebhookDeliveryRoute`. `ClientWithResponsesInterface` gains `SendTestWebhookEventRouteWithResponse`, `SendTestWebhookEventRouteWithBodyWithResponse` and `RedeliverWebhookDeliveryRouteWithResponse`. Custom implementations or mocks must add them.
- Breaking: the `SMB`-prefixed types are removed and replaced by `Reception`-prefixed ones. For example `SMBAgentInfoResponse` is now `ReceptionAgentInfoResponse`, `SMBCreateServiceRequest` is `ReceptionCreateServiceRequest`, `SMBWidgetAppearance` is `ReceptionWidgetAppearance` and `SMBTurnEagerness` is `ReceptionTurnEagerness`, with their enum constants (currencies, placements, service kinds, deactivation reasons).
- Breaking: `LocationResponse` is replaced by `ReceptionLocationResponse`. `CustomerFacingConfigOutput` and `CustomerFacingConfigPatch` become `ReceptionCustomerFacingConfigOutput` and `ReceptionCustomerFacingConfigPatch`. `ServiceUpdateResponse` becomes `ReceptionServiceUpdateResponse`.
- Breaking: the `UnderscoreId` field is removed from `SMBAssetResourceDBModel`, `SMBKnowledgeSourceDBModel`, `SMBPhoneAssignmentDBModel`, `SMBProductDBModel`, `SMBServiceDBModel` and `SMBStaffResourceDBModel`. Each has an `Id` field instead.
- Breaking: removes `UniqueListAnnotatedIntFieldInfoAnnotationNoneTypeRequiredTrueMetadataGeGe0LeLe6`.
- Adds the webhook test and redeliver endpoints: `SendTestWebhookEventRoute`, `SendTestWebhookEventRouteWithBody`, `RedeliverWebhookDeliveryRoute` and their `WithResponse` variants, with the `New...Request` builders and `Parse...Response` functions.
- Adds `SendTestWebhookEventRouteJSONRequestBody`, `BodySendTestWebhookEventV1WorkspaceWebhooksWebhookIdTestPost`, `WebhookSendResultResponseModel`, and the `WebhookOutcome` and `WebhookTypes` enums with their constants.
- Adds `LogRedactedFields` to `WebhookHMACSettings` and `BodyUpdateWorkspaceWebhookV1WorkspaceWebhooksWebhookIdPatch`.
- Adds `ServiceTier` to `CustomGuardrailConfig`, `AllowInterruptionsOnEntry` to `WorkflowOverrideAgentNodeModelInput` and `WorkflowOverrideAgentNodeModelOutput`, and `WrittenDynamicVariables` to `ProcedureListItemResponseModel` and `ProcedureRefResponseModel`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.14.0, 2026-11-13

- Breaking: `ClientInterface` gains 12 methods and `ClientWithResponsesInterface` gains 12 methods, for the new endpoints below. Custom implementations or mocks of these interfaces must add the methods.
- Adds the agent conversation message endpoints: `CreateAgentConversationRoute`, `SendConversationMessageRoute`, `SendConversationMessageStreamRoute`, `GetConversationTurnRoute` and `StreamConversationTurnEventsRoute`, with `WithBody` and `WithResponse` variants on `Client` and `ClientWithResponses`, plus the matching `New...Request` builders and `Parse...Response` functions.
- Adds request and response types for them, such as `CreateAgentConversationRequest`, `CreateAgentConversationResponse`, `SendConversationMessageRequest`, `SendConversationMessageStreamRequest`, `ConversationTurn`, `StreamEnvelope` and `ConversationInitiationSourceAgentMessagesApi`.
- Adds the message input and output item types `UserMessageInputItem`, `ContextualUpdateInputItem`, `ClientToolResultItem`, `TextOutputItem`, `FileContentPart`, `TextContentPart`, `Base64FileSource` and `FileIdSource`, with their enum constants.
- Adds streamed event types such as `AgentResponseClientEvent`, `AgentReasoningResponsePartClientEvent`, `AgentChatResponsePartClientEvent`, `ClientToolCallEvent`, `AgentToolRequestStreamedEvent`, `AgentToolResponseStreamedEvent` and `StreamEndedEvent`.
- Adds the subagent dependents endpoint: `GetAgentSubagentDependentsRoute` and its `WithResponse` variant, with `GetAgentSubagentDependentsResponseModel`.
- Adds subagent configuration: `SubagentConfig` on `AgentConfigAPIModelInput` and `AgentConfigAPIModelOutput`, with `SubagentConfigInput`, `SubagentConfigOutput`, `SubAgentInput`, `SubAgentOutput` and `SelfSubagent`.
- Adds the knowledge base chunking override endpoints: `GetChunkingOverrideRoute`, `UpdateChunkingOverrideRoute` and `UpdateChunkingOverrideRouteWithBody`, with `ChunkingOverride`, `ChunkingOverrideRequestModel`, `GetDocumentChunkingOverrideResponseModel` and `UpdateDocumentChunkingOverrideRequestModel`.
- Adds `ChunkingOverride` to the `GetKnowledgeBase...ResponseModel` and `GetKnowledgeBaseSummary...ResponseModel` types for files, folders, text and URLs.
- Adds the `BytedanceSeedance25RequestResolutionN4k` constant.
- Reworded the `DependentAgents` deprecation comment on four knowledge base summary types: the field is now documented as always empty.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.13.0, 2026-11-12

- Breaking: `ClientInterface` gains `CheckContentProvenanceWatermarkWithBody` and `ClientWithResponsesInterface` gains `CheckContentProvenanceWatermarkWithBodyWithResponse`. Custom implementations or mocks of these interfaces must add the methods.
- Adds the watermark check endpoint: `CheckContentProvenanceWatermarkWithBody` on `Client`, `CheckContentProvenanceWatermarkWithBodyWithResponse` on `ClientWithResponses`, `NewCheckContentProvenanceWatermarkRequestWithBody` and `ParseCheckContentProvenanceWatermarkResponse`.
- Adds the watermark types `CheckContentProvenanceWatermarkParams`, `CheckContentProvenanceWatermarkMultipartRequestBody`, `CheckContentProvenanceWatermarkResponse`, `BodyCheckWatermarkV1ContentProvenanceWatermarkPost`, `WatermarkCheck` and `WatermarkDetails`.
- Adds transfer rules to agent transfer tools: `TransferRules` on `TransferToNumberToolConfigInput` and `TransferToNumberToolConfigOutput`, with `TransferRuleInput` and `TransferRuleOutput`.
- Adds provider transfer types in Input and Output forms: `TwilioTransfer...`, `SIPTransfer...` and `ExotelTransfer...`, with config types such as `TwilioColdBlindTransferConfigInput`, `TwilioWarmConferenceTransferConfigInput`, `SIPColdReferTransferConfigInput`, `SIPColdConferenceTransferConfigInput`, `ExotelColdBlindTransferConfigInput` and `ExotelWarmTransferConfigInput`.
- Adds transfer destination types in Input and Output forms: `PhoneDestination...`, `PhoneDynamicVariableDestination...`, `SipUriDestination...` and `SipUriDynamicVariableDestination...`.
- Adds `ProviderConfigs` to `WorkflowPhoneNumberNodeModelInput` and `WorkflowPhoneNumberNodeModelOutput`.
- Adds the permission constants `PermissionTypeWatermark`, `PermissionTypeAgentsEnvironmentVariablesWrite`, `WorkspaceGroupPermissionWatermark` and `WorkspaceGroupPermissionAgentsEnvironmentVariablesWrite`.
- Raises the Go toolchain to 1.26.11 in `go.mod` and `Dockerfile.dev`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.12.0, 2026-11-11

- Breaking: removes the campaign outcome endpoint. `SetCampaignOutcome`, `SetCampaignOutcomeWithBody`, `SetCampaignOutcomeWithResponse` and `SetCampaignOutcomeWithBodyWithResponse` are gone from `Client`, `ClientWithResponses`, `ClientInterface` and `ClientWithResponsesInterface`. Custom implementations or mocks of these interfaces can drop the methods.
- Breaking: removes `SetCampaignOutcomeParams`, `SetCampaignOutcomeJSONRequestBody`, `SetCampaignOutcomeRequest`, `SetCampaignOutcomeResponse`, `NewSetCampaignOutcomeRequest`, `NewSetCampaignOutcomeRequestWithBody` and `ParseSetCampaignOutcomeResponse`.
- Breaking: removes the `Outcome` field from `CampaignResponse` and `SubmitCampaignRequest`.
- Breaking: removes the `DataCollectionOutcome` and `EvaluationCriterionOutcome` types, with their `...Type` enums, the `DataCollectionOutcomeEquals0` to `DataCollectionOutcomeEquals3` constants and `DataCollectionOutcome_Equals_Item`.
- Adds the optional `NumbersFormat` and `SecondaryLanguageCodes` fields to `BodySpeechToTextV1SpeechToTextPost`. `NumbersFormat` has the new type `BodySpeechToTextV1SpeechToTextPostNumbersFormat` with the constants `BodySpeechToTextV1SpeechToTextPostNumbersFormatDigits` and `BodySpeechToTextV1SpeechToTextPostNumbersFormatWords`.
- Adds `CancelsImmediately` to `ExtendedSubscriptionResponseModel`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.11.0, 2026-11-10

- Breaking: `ClientInterface` gains 26 methods and `ClientWithResponsesInterface` gains 21. They cover campaigns (`SubmitCampaign`, `GetCampaign`, `ListCampaigns`, `PauseCampaign`, `ResumeCampaign`, `StopCampaign`, `PauseAllCampaigns`, `StopAllCampaigns`, `ExportCampaign`, `SetCampaignOutcome`), attention items (`ListAttention`, `ResolveAttention`, `RetryAttention`) and workspace config (`GetWorkspaceConfig`, `ReplaceWorkspaceConfig`). Custom implementations or mocks of these interfaces must add the methods.
- Adds the matching methods to `Client` and `ClientWithResponses`, including `GetCampaignProgress`, `GetCampaignLead`, `GetCampaignFollowUpRequests`, `ListCampaignCalls`, `ListCampaignLeads`, `SuppressLead` and `GetConversationFileRoute`, plus the `WithBody` and `WithResponse` variants.
- Breaking: the `XiWorkspaceId` field changes from `*string` to `string` in all `Smb...Params` types, for example `SmbListStaffParams` and `SmbCreateProductParams`. Callers must pass a value instead of a pointer.
- Breaking: removes the `SMBTierEconomics` type, with `IvcVoiceLimit`, `KnowledgeSourceLimit` and `PoolOutboundSmsDailyLimit`. Adds `ResellerTierEconomics`.
- Breaking: removes the `VOICECATEGORYFamous` constant.
- Adds campaign types such as `SubmitCampaignRequest`, `CampaignResponse`, `CampaignConfigInput`, `CampaignConfigOutput`, `CampaignStatus`, `CampaignProgressResponse`, `LeadView`, `CallView`, `AttentionView`, `AttentionStatus` and `ReplaceWorkspaceConfigRequest`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.10.1, 2026-11-08

- Adds the optional `EvaluatedAgentId` and `EvaluatedBranchId` fields (`*string`) to `RunConversationEvaluationsRequest`. `EvaluatedAgentId` picks the agent whose evaluation result to rerun when a conversation transferred between agents. `EvaluatedBranchId` picks the branch of that agent.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.10.0, 2026-11-07

- Breaking: `AgentKnowledgeBaseRagQueryRequestModel.Query` changes from `string` to `*string`, and `AgentKnowledgeBaseRagQueryResponseModel.RetrievalQuery` changes from `string` to `*string`. Callers must change their code.
- Breaking: removes the `SMBPhoneAssignmentDBModelProvider` type and its constants `SMBPhoneAssignmentDBModelProviderSipTrunk` and `SMBPhoneAssignmentDBModelProviderTwilio`. Use the new `SMBPhoneProvider` type with `SMBPhoneProviderSipTrunk` and `SMBPhoneProviderTwilio`. The `Provider` field on `SMBPhoneAssignmentDBModel` now has type `*SMBPhoneProvider`.
- Adds `Documents` and `Strategy` (`*SearchStrategy`) to `AgentKnowledgeBaseRagQueryRequestModel`, and `Document`, `Listing` and `Strategy` to `AgentKnowledgeBaseRagQueryResponseModel`.
- Adds the types `AgentKnowledgeBaseRagDocumentResponseModel`, `AgentKnowledgeBaseRagListingEntryResponseModel` and `AgentKnowledgeBaseRagListingResponseModel`.
- Adds `CreatedAtUnixMs` to `ConversationHistoryTranscriptCommonModelInput`, `ConversationHistoryTranscriptCommonModelOutput` and `ConversationHistoryTranscriptResponseModel`.
- Adds `IdempotencyKey` to `CreatePhoneAssignmentRequest` and `ProvisionResellerWorkspaceRequest`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.9.0, 2026-11-06

- Breaking: `ClientInterface` gains `UpdateWorkspaceMemberUsageLimit` and `UpdateWorkspaceMemberUsageLimitWithBody`, and `ClientWithResponsesInterface` gains `UpdateWorkspaceMemberUsageLimitWithResponse` and `UpdateWorkspaceMemberUsageLimitWithBodyWithResponse`. Custom implementations or mocks of these interfaces must add the methods.
- Adds `UpdateWorkspaceMemberUsageLimit` and `UpdateWorkspaceMemberUsageLimitWithBody` to `Client`, and the matching `WithResponse` methods to `ClientWithResponses`.
- Adds `UpdateWorkspaceMemberUsageLimitParams`, `UpdateWorkspaceMemberUsageLimitJSONRequestBody`, `UpdateWorkspaceMemberUsageLimitResponse`, `UpdateMemberUsageLimitRequestModel`, `UpdateMemberUsageLimitResponseModel`, `NewUpdateWorkspaceMemberUsageLimitRequest`, `NewUpdateWorkspaceMemberUsageLimitRequestWithBody` and `ParseUpdateWorkspaceMemberUsageLimitResponse`.
- Adds the `PlainPlatformMetadata` and `ZendeskPlatformMetadata` types with their `ConversationInitiationSource` enums, and the `IntegrationTriggerId` and `PlatformMetadata` fields on `AsyncConversationMetadata`.
- Adds the `PS256`, `PS384` and `PS512` algorithm constants, for example `CreateOAuth2JWTRequestAlgorithmPS256`, to the OAuth2 JWT and private key JWT request and response types.
- Adds `ExtraHeaders` to `CreateOAuth2JWTRequest`, `UpdateOAuth2JWTRequest`, `OAuth2JWTResponse`, `CreatePrivateKeyJWTRequest` and `PrivateKeyJWTResponse`, and `JwtUsage` to the OAuth2 JWT request and response types, with the `...JwtUsage` enum types (`AuthorizationGrant`, `ClientAuthentication`).
- Adds `ReasoningEffort` to `PromptAgentAPIModelOverrideConfig`, `PromptAgentAPIModelOverrideInput` and `PromptAgentAPIModelOverrideOutput`, and `TriggeredGuardrails` to `UnitTestRunResponseModel`.
- Adds the constants `AgentConversationTicketSortByLastReported`, `AgentDefinitionSourceMcp` and `AuditActivityNameArchitectMemberSpendLimitsUpdate`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.8.0, 2026-11-05

- Restores the SMB (small business) API that v0.7.0 removed: the `Smb...` methods on `Client` and `ClientWithResponses` (for example `SmbGetAgentInfo`, `SmbListServices`, `SmbAddUrlSource`, `SmbAssignPhoneNumber`, `SmbListResellerInvoices`), their `...WithBody` and `...WithResponse` variants, and the `ParseSmb...Response` functions. The ElevenLabs spec has these endpoints again.
- Restores SMB request, response and enum types, such as `AddUrlRequest`, `AgentRule`, `CreatePhoneAssignmentRequest`, `HolidayResponseModel`, `LocationResponse`, `KnowledgeSourceStatus`, `PricingMode`, `ResellerInvoiceDetail` and `CreateTeamInviteRequest`.
- Adds `WorkspaceUsage` and `WorkspaceUsageWithBody` on `Client`, the matching `WorkspaceUsageWithResponse` methods on `ClientWithResponses`, `ParseWorkspaceUsageResponse`, and the usage filter types `MetronomeUsageColumnFilter` and `NewWorkspaceUsageRequest`.
- Adds the `AuditActivityName` and `AuditClassName` enum types with their constants.
- Changes `GetWorkspaceAuditLogsParams.ActivityName` from `*string` to `*AuditActivityName` and `ClassName` from `*string` to `*AuditClassName`. Callers must change their code.
- Removes the `AudioFormatAudiopcma` constant from `AudioFormat`.
- Adds the `LibraryVoiceMatch` field to `AddVoiceIVCResponseModel`, `SyncStatus` to `AgentBranchResponse` and `AgentBranchSummary`, `Cost` and `CostFiat` to `ConversationSummaryResponseModel`, and `DataCollectionFilter` and `DynamicVariableFilter` to `GetConversationHistoriesRouteParams`.
- `ClientInterface` and `ClientWithResponsesInterface` gain the SMB and `WorkspaceUsage` methods, so custom implementations or mocks must add them.

## v0.7.0, 2026-11-03

- Removes the SMB (small business) API from `Client` and `ClientWithResponses`: all `Smb...` methods (for example `SmbGetAgentInfo`, `SmbListServices`, `SmbAddUrlSource`, `SmbAssignPhoneNumber`, `SmbActivateCustomerFacingAgent`, `SmbGetResellerInvoice`), their `...WithBody` and `...WithResponse` variants, and the `ParseSmb...Response` functions. The ElevenLabs spec no longer has these endpoints.
- Removes the SMB request, response and enum types, such as `AddUrlRequest`, `AgentRule`, `CreatePhoneAssignmentRequest`, `CustomerFacingConfigOutput`, `HolidayResponseModel`, `LocationResponse`, `KnowledgeSourceStatus`, `PricingMode`, `RulePriority`, `TeamInviteRequest`, `WorkingHours` and `WorkspaceNow`.
- Adds analysis item methods: `ListAnalysisItemsRoute`, `CreateAnalysisItemRoute`, `GetAnalysisItemRoute`, `UpdateAnalysisItemRoute`, `DeleteAnalysisItemRoute`, `CopyAnalysisItemRoute`, `ListAnalysisItemVersionsRoute`, `GetAnalysisItemDependentAgentsRoute` and `UpdateAnalysisItemAttachmentsRoute`, with their `...WithBody` and `...WithResponse` variants and types such as `AnalysisItemResponseModel`, `AnalysisItemKind` and `BinaryScoring`.
- Adds conversation group methods: `ListConversationGroupsRoute`, `CreateConversationGroupRoute`, `GetConversationGroupRoute`, `UpdateConversationGroupRoute`, `SetConversationGroupRoute`, `ClearConversationGroupRoute` and `DeleteConversationGroupRoute`, with `CreateRealtimeConversationGroupRequestModel`.
- Adds the `Auth` field to `CreateSpeechEngineRequest`, `UpdateSpeechEngineRequest` and `SpeechEngineResponse`, and `Reroutes` to `WorkflowEdgeModelInput` and `WorkflowEdgeModelOutput`.
- Adds the `DataCollectionValueSchema` types and the `LLMAnyOfJsonSchemaProperty`, `LLMArrayJsonSchemaProperty` and `LLMObjectJsonSchemaProperty` types, each in an Input and Output form.
- `WorkflowEdgeModelOutput` is no longer comparable with `==`.
- `ClientInterface` and `ClientWithResponsesInterface` lose the `Smb...` methods and gain the new route methods, so custom implementations or mocks must change.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.6.6, 2026-10-31

- Adds SMB customer-facing agent methods: `SmbListCustomerFacingAgents`, `SmbUpdateCustomerFacingAgent` and `SmbActivateCustomerFacingAgent`, with the types `SMBCustomerFacingAgentResponse`, `SMBUpdateCustomerFacingAgentRequest`, `CustomerFacingConfigOutput` and `CustomerFacingConfigPatch`.
- Adds SMB agent rule, transfer rule and procedure methods: `SmbAddAgentRule`, `SmbUpdateAgentRule`, `SmbDeleteAgentRule`, `SmbAddTransferRule`, `SmbUpdateTransferRule`, `SmbDeleteTransferRule`, `SmbListAgentProcedures`, `SmbAddAgentProcedure`, `SmbUpdateAgentProcedure` and `SmbDeleteAgentProcedure`, with request types such as `SMBCreateAgentRuleRequest`, `SMBCreateTransferRuleRequest` and `SMBCreateProcedureRequest`, and the `SMBProcedure`, `SMBTransferRule` and `RulePriority` types.
- Adds SMB phone number methods: `SmbListWorkspacePhoneAssignments`, `SmbAssignPhoneNumber`, `SmbReassignPhoneToAgent` and `SmbReleasePhoneAssignment`, with `CreatePhoneAssignmentRequest`, `ReassignPhoneRequest`, `SMBPhoneAssignmentDBModel` and `SMBPhoneRegulatoryStatus`.
- Adds reseller billing methods: `SmbListResellerInvoices`, `SmbGetResellerInvoice` and `SmbListResellerUpcomingPayments`, with `ResellerInvoiceSummary`, `ResellerInvoiceDetail`, `ResellerInvoiceLine`, `ResellerInvoiceStatus` and `ResellerUpcomingPayment`.
- Every new method has a `...WithBody` variant where it takes a body, a `...WithResponse` variant on `ClientWithResponses`, and a `ParseSmb...Response` function.
- Adds the optional fields `NoisyEnvironmentMessage` to `TurnConfig`, `TurnConfigOverride`, `TurnConfigOverrideConfig` and `TurnConfigWorkflowOverride`, `NoisyEnvironmentDetection` to `TurnConfig`, `NoisyEnvironmentMessageTranslation` to `LanguagePresetInput` and `LanguagePresetOutput`, and `CreatedByUserId` to `ListTestInvocationsRouteParams`.
- Adds the types `SMBWidgetAppearance`, `SMBTurnEagerness`, `ApplicationNumberType`, `PhoneNumber`, `SupportedLang` and `AgentRule`, with their enum constants.
- The `ClientInterface` and `ClientWithResponsesInterface` interfaces gain the new methods, so custom implementations or mocks of them must add the new methods.
- Doc comments changed: `NoVerbatim` no longer says it is limited to the scribe_v2 model, and the `ExpiresAtUnix` comments note that a workspace may disallow never-expiring API keys.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.6.5, 2026-10-30

- Adds the optional `AgentMessageCount` and `UserMessageCount` fields (`*int`) to `ConversationSummaryResponseModel` and `GetConversationResponseModel`. They count agent and user transcript turns that have text. Both are nil for older conversations whose transcript was deleted.
- The doc comment on `ConversationSummaryResponseModel.MessageCount` now says tool-only turns are not counted.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.6.4, 2026-10-29

- Adds the SMB (small business) API: `Client` and `ClientWithResponses` get `Smb...` methods, each with a `...WithResponse` variant, for agent info (`SmbGetAgentInfo`, `SmbUpdateAgentInfo`), services (`SmbListServices`, `SmbCreateService`, `SmbGetService`, `SmbUpdateService`, `SmbDeleteService`, `SmbConfirmServiceUpdate`), locations, staff members, holidays and knowledge sources (`SmbAddUrlSource`, `SmbUploadKnowledgeSourceWithBody`, `SmbListKnowledgeSources`, `SmbGetKnowledgeSource`, `SmbDeleteKnowledgeSource`).
- Adds reseller methods: `SmbListResellerWorkspaces`, `SmbResellerProvisionWorkspace`, `SmbListResellerTierLadder`, `SmbAssignResellerTier`, `SmbChangeResellerTier`, `SmbUnassignResellerTier`, `SmbCancelResellerPendingDowngrade` and `SmbRestoreResellerSubscription`.
- Adds the request, response and enum types for these endpoints, such as `SMBAddOn`, `SMBAgentInfoResponse`, `HolidayResponseModel`, `LocationResponse`, `ResellerWorkspaceSummary`, `ProvisionResellerWorkspaceRequest`, `KnowledgeSourceStatus`, `IngestFailure` and `PricingMode`.
- Adds the fields `AutoRemove`, `EnableAutoSync`, `MinimumFrequencyDays` and `TightenOnly` to `BodyUpdateDocumentV1ConvaiKnowledgeBaseDocumentationIdPatch`, and `QaComment` to `PatchAgentConversationTicketRequestModel`.
- Adds the constants `LLMGpt61Terra` and `PermissionTypeAgentsArchitect`.
- The `ClientInterface` and `ClientWithResponsesInterface` interfaces gain the new methods, so custom implementations or mocks of them must add the new methods.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.6.3, 2026-10-28

- Adds the optional `CallResult` field (`*CallResult`) to `WhatsAppConversationInfo`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.6.2, 2026-10-28

- Updated Semgrep in the development image to 1.182.1 and refreshed its locked dependencies. certifi 2026.10.23 drops the emSign root CAs whose intermediate keys were compromised (GHSA-6q48-6c7w-9gw2).
- Dependabot no longer opens pull requests for `mcp` or the OpenTelemetry packages in `requirements-semgrep.txt`. Semgrep pins their versions itself, so bumping one of them on its own cannot install.
- Updated kin-openapi, which the code generator uses, from 0.142.0 to 0.149.0. The newer version fixes several panics on malformed specs reported in GitHub security advisories.
- The security scan merges its two gitleaks runs into one SARIF run. GitHub code scanning rejects a report with two runs from the same tool, so no scan results had been uploaded.

## v0.6.1, 2026-10-27

- The development image is based on Debian (`golang:1.26.10-trixie`) instead of Alpine. Alpine keeps only the latest build of each package, so the exact pins broke the image build whenever a package was updated. System packages now come from the snapshot.debian.org date the base image was built from, which keeps them fixed for a given base image digest. jq 1.8.2, shellcheck 0.11.0 and shfmt 3.13.1 keep their versions, and Semgrep runs in its own virtual environment.

## v0.6.0, 2026-10-27

- Breaking: `AutoDiscover` is removed from `AutoSyncInfo`. Upstream had marked it deprecated with no effect. Callers that set it must change their code.
- Breaking: `ClientInterface` gains `DeleteEnvironmentVariable` and `ClientWithResponsesInterface` gains `DeleteEnvironmentVariableWithResponse`. Custom implementations or mocks of these interfaces must add the methods.
- Adds `DeleteEnvironmentVariable` to `Client` and `DeleteEnvironmentVariableWithResponse` to `ClientWithResponses`. The call is DELETE `/v1/convai/environment-variables/{env_var_id}`.
- Adds `DeleteEnvironmentVariableParams`, `DeleteEnvironmentVariableResponse`, `NewDeleteEnvironmentVariableRequest` and `ParseDeleteEnvironmentVariableResponse`.
- Adds `ExpiresAtUnix` to `BodyCreateServiceAccountApiKeyV1ServiceAccountsServiceAccountUserIdApiKeysPost`, `BodyEditServiceAccountApiKeyV1ServiceAccountsServiceAccountUserIdApiKeysApiKeyIdPatch` and `WorkspaceApiKeyResponseModel`. On update it is a union type, `BodyEditServiceAccountApiKeyV1ServiceAccountsServiceAccountUserIdApiKeysApiKeyIdPatch_ExpiresAtUnix`, that takes an integer or the `Clear` and `NoUpdate` values.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.5.1, 2026-10-24

- Adds the `AgentDefinitionSourceArchitect` value. `AgentDefinitionSource.Valid` now accepts `"architect"`.
- Adds `MobileFullscreen` to `WidgetConfigInput`, `WidgetConfigOutput` and `WidgetConfigResponseModel`.
- Marks the dubbing operations `ListDubs`, `CreateDubbing`, `DeleteDubbing`, `GetDubbedMetadata`, `GetDubbedFile` and `GetDubbingTranscripts` as deprecated upstream, along with their `WithResponse` variants and `CreateDubbingMultipartRequestBody`. The methods still work.
- Updates the doc comment on the agent duplicate methods: the new agent now gets a copy of the live traffic split, with any share held by an uncopied branch moved to main.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.5.0, 2026-10-23

- Breaking: `OwnerView` is removed from `ListProductsParams` and `ListServicesParams`. Callers that set it must change their code. The owner listings now use the new `OwnerListProductsParams` and `OwnerListServicesParams` tool types.
- Breaking: `LLMInfoModel` is no longer comparable, because the new `AvailableServiceTiers` field is a slice. Code that compares `LLMInfoModel` values with `==` or uses them as map keys must change.
- `LLMInfoModel.AvailableServiceTiers` is a required field with no `omitempty`.
- Adds the `LLMServiceTier` type with `LLMServiceTierStandard` and `LLMServiceTierFast`, and a `ServiceTier` field on `LLMUsageCalculatorRequestModel`, `LLMUsageCalculatorPublicRequestModel`, `PromptAgentAPIModelInput`, `PromptAgentAPIModelOutput`, `PromptAgentAPIModelWorkflowOverrideInput` and `PromptAgentAPIModelWorkflowOverrideOutput`.
- Adds the owner SMB tool types `OwnerGetClientAppointmentsParams`, `OwnerListAssetsParams`, `OwnerListLocationsParams`, `OwnerListProductsParams`, `OwnerListServicesParams` and `OwnerListStaffParams`, each with a `SmbToolType` enum. `SMBToolConfig_Params` gains matching `As...`, `From...` and `Merge...` methods for each.
- Adds `StartProcedureIds` to `ConversationInitiationClientDataInternal`, `ConversationInitiationClientDataRequestInput` and `ConversationInitiationClientDataRequestOutput`. The doc comment on `EnableProcedureIdsFromClient` now covers `start_procedure_ids`.
- Adds `PerResourceTimezones` to `CreateAssetParams` and `UpdateAssetParams`.
- Adds the `AgentDeploymentSourceDuplicate` value.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.4.0, 2026-10-22

- Breaking: `RebaseBranchOntoMain` now takes a JSON request body. `Client.RebaseBranchOntoMain`, `ClientInterface.RebaseBranchOntoMain`, `ClientWithResponses.RebaseBranchOntoMainWithResponse` and `NewRebaseBranchOntoMainRequest` gain a `RebaseBranchOntoMainJSONRequestBody` argument after the params, so callers must change their code.
- Adds `RebaseBranchOntoMainWithBody`, `RebaseBranchOntoMainWithBodyWithResponse` and `NewRebaseBranchOntoMainRequestWithBody` for sending a raw body. The body type is `BodyRebaseABranchOntoMainV1ConvaiAgentsAgentIdBranchesBranchIdRebasePost`.
- Adds `UpdateTestInvocationRoute` and `UpdateTestInvocationRouteWithBody` to `Client` and `ClientInterface`, with `UpdateTestInvocationRouteWithResponse` and `UpdateTestInvocationRouteWithBodyWithResponse` on `ClientWithResponses` and `ClientWithResponsesInterface`. The call is PATCH `/v1/convai/test-invocations/{test_invocation_id}`.
- Adds `UpdateTestInvocationRouteParams`, `UpdateTestInvocationRouteJSONRequestBody`, `UpdateTestInvocationRouteResponse`, `UpdateTestSuiteInvocationRequestModel`, `NewUpdateTestInvocationRouteRequest`, `NewUpdateTestInvocationRouteRequestWithBody` and `ParseUpdateTestInvocationRouteResponse`.
- Adds `Name` to `RunAgentTestsRequestModel`, `GetTestSuiteInvocationResponseModel` and `TestInvocationSummaryResponseModel`.
- The minimum Go version in `go.mod` is now 1.26.10, which picks up the fix for GO-2026-6809 in `crypto/x509`. The development image and the setup notes use the same version.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.3.0, 2026-10-21

- Breaking: the speech to speech multipart body types are renamed. `BodySpeechToSpeechV1SpeechToSpeechVoiceIdPost` becomes `BodyVoiceChangerV1VoiceChangerVoiceIdPost`, and `BodySpeechToSpeechStreamingV1SpeechToSpeechVoiceIdStreamPost` becomes `BodyVoiceChangerStreamingV1VoiceChangerVoiceIdStreamPost`. Callers that use the old names must change their code.
- Breaking: the matching `FileFormat` types are renamed the same way, including the `Other` and `PcmS16le16` constants, for example `BodyVoiceChangerV1VoiceChangerVoiceIdPostFileFormat` and `BodyVoiceChangerStreamingV1VoiceChangerVoiceIdStreamPostFileFormatPcmS16le16`.
- Adds `ExcludePatterns` to `BodyCreateCrawlJobV1ConvaiKnowledgeBaseCrawlPost` and `GetCrawlJobResponseModel`.
- Adds `OwnerView` to `ListProductsParams` and `ListServicesParams`.
- Adds `CloneStrength` to `VoiceSettingsResponseModel` and `ToDialogueSettingsResponseModel`.
- Adds `VoiceSurchargeCharge` to `ConversationChargingCommonModel`.
- Adds the `SFXModelIdElevenTextToSoundV3` value.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.2.0, 2026-10-20

- Breaking: `SoundGenerationParams.OutputFormat` changes from `*AllowedOutputFormats` to an anonymous union struct, so callers that set it must change their code.
- Breaking: the `ToolTypeApiIntegrationMcp` constant is removed from `ToolType`, and `ToolType.Valid` no longer accepts `"api_integration_mcp"`.
- Adds `CreateRealtimeSession` and `CreateRealtimeSessionWithBody` to `Client` and `ClientInterface`, with `CreateRealtimeSessionWithResponse` and `CreateRealtimeSessionWithBodyWithResponse` on `ClientWithResponses` and `ClientWithResponsesInterface`. New types include `CreateRealtimeSessionParams`, `CreateRealtimeSessionJSONBody`, `CreateRealtimeSessionResponse`, `CreateClientSecretRequest`, `ClientSecretResponse`, `ExpiresAfter` and `RealtimeModel`.
- Adds the OpenAI realtime session types: `OpenAISessionConfigInput`, `OpenAISessionConfigOutput`, the audio config types, `OpenAIFunctionTool`, `OpenAIMCPTool`, `OpenAITurnDetection`, `OpenAITracingConfiguration`, `AudioFormat`, `AudioInputPacing`, `Eagerness` and `TurnDetectionType`.
- Adds `DisableServiceAccountApiKey` and `DisableServiceAccountApiKeyWithResponse` with `DisableServiceAccountApiKeyParams` and `DisableServiceAccountApiKeyResponse`.
- Adds the `AgentSortByUpdatedAt` value, `UpdatedAtUnixSecs` on `AgentSummaryResponseModel` and `SpeechEngineSummaryResponse`, `Description` on `BodyUpdateAgentBranchV1ConvaiAgentsAgentIdBranchesBranchIdPatch`, `Force` on `DeleteAgentRouteParams`, and `SourceBranchId` on `RebaseBranchOntoMainParams` and `RebasePreviewRouteParams`.
- Adds `VoiceSharingResponseModelReviewStatusDeclinedResubmittable`.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.1.4, 2026-10-17

- Documentation only. The agent skill explains how to look up every endpoint, parameter and model with `go doc` or on pkg.go.dev, and declares its license.
- The skill no longer lists the API credentials under OpenClaw's `requires.env`, which kept OpenClaw from loading it until they were set. It requires only `go`; the credentials are still documented as what your program reads.
- The README points to the full API reference, and the examples in the README and the skill were checked against the current code.
- The README says most, not every, `...Params` struct has an `XiApiKey` field.

## v0.1.3, 2026-10-17

- Documentation only. The README and `AGENTS.md` describe the daily regeneration workflow: what it checks, how it fixes failing checks, how it picks the next version and which paths a fix may not touch.

## v0.1.2, 2026-10-17

- The client adds `ListEnvironments`, `CreateEnvironment` (and `CreateEnvironmentWithBody`) and `DeleteEnvironment` to `Client`, `ClientInterface`, `ClientWithResponses` and `ClientWithResponsesInterface`, with the matching `WithResponse` methods.
- These endpoints add the `CreateEnvironmentRequest`, `EnvironmentResponse`, `EnvironmentsListResponse`, `ListEnvironmentsParams`, `CreateEnvironmentParams`, `DeleteEnvironmentParams`, `ListEnvironmentsResponse`, `CreateEnvironmentResponse` and `DeleteEnvironmentResponse` types.
- The doc comment on `UpdateEnvironmentVariableRequest.Values` and `UpdateEnvironmentVariable` now says that null removes the value for an environment, not the environment itself, and points to the new `DeleteEnvironment` method to remove an environment.
- Regenerated from the ElevenLabs OpenAPI spec, still version 1.0.

## v0.1.1, 2026-10-16

- Added the `go-elevenlabs` agent skill. It installs with `claude plugin install go-elevenlabs@psyb0t` in Claude Code, `codex plugin add go-elevenlabs@psyb0t` in Codex and `openclaw skills install @psyb0t/go-elevenlabs` from ClawHub.

## v0.1.0, 2026-10-16

- Added `elevenlabs`, a REST client generated with oapi-codegen from the ElevenLabs OpenAPI 3.1 document (spec version 1.0, 318 paths).
- `make generate` downloads the current spec from `api.elevenlabs.io`, patches the two shapes that break the generated code (duplicate `anyOf`/`oneOf` unions, a schema named like an operation's params type), and regenerates the client. The spec is not committed.

---
url: https://docs.fish.audio/api-reference/sdk/python/types/
title: Types - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:58:20.760629+00:00
---

# Types - Fish Audio

> Source: https://docs.fish.audio/api-reference/sdk/python/types/

## On this page

Back to top

  * fishaudio.types.agents.responses
  * AgentOrbAvatar Objects
    * color_1
    * color_2
  * AgentImageAvatar Objects
    * url
  * AgentTemplateRef Objects
    * key
    * version
  * Agent Objects
    * publication_state
    * restrict_origins
    * overrides_allowed
    * avatar
    * template
  * AgentDisclosureConfig Objects
    * mode
    * text
    * voice_id
    * speed
    * audio_asset_id
  * AgentPromptConfigView Objects
    * first_message_start
    * first_message_max_wait_ms
    * first_message_interruptible
    * disclosure
  * AgentVoiceConfig Objects
    * voice_id
    * engine
    * live3_prompt
    * live3_fallback
    * effect
    * background_sound
  * AgentAsrConfig Objects
    * strict_language
  * AgentBackchannelConfig Objects
    * enabled
    * strength
  * AgentReengageStep Objects
    * after_seconds
    * message
  * AgentReengageConfig Objects
    * enabled
    * steps
    * exhausted_action
    * exhausted_after_seconds
  * AgentTransferPressKeys Objects
    * enabled
    * instructions
  * AgentTransferDestination Objects
    * phone_number
    * sip_uri
    * post_dial_digits
    * headers
    * warm_briefing_type
    * warm_human_detection
    * warm_press_keys
    * warm_consult_uses_agent_settings
    * warm_connected_tone
    * warm_connected_announcement_mode
    * warm_connected_announcement_instructions
    * warm_connected_announcement_message
    * auth_username
  * AgentOutboundVoicemailConfig Objects
  * AgentVoicemailDetectionConfig Objects
    * enabled
    * action
    * message_mode
    * message
  * AgentOutboundConfig Objects
    * voicemail_detection
  * AgentKeypadMenu Objects
  * AgentKeypadInput Objects
  * AgentEchoGuard Objects
    * web_voice
    * phone_inbound
    * phone_outbound
  * AgentTurnDetector Objects
    * model
  * AgentConversationConfig Objects
    * interruption_sensitivity
    * backchannel
    * reengage
    * hangup_farewell_mode
    * hangup_farewell_message
    * echo_guard
    * turn_detector
  * AgentPressKeysConfig Objects
    * enabled
  * AgentSystemToolsConfig Objects
    * press_keys
  * AgentIntegrationPreToolSpeech Objects
  * AgentIntegration Objects
    * connection_id
    * provider_key
    * connection_name
    * account_email
    * enabled_tools
    * confirm_before_write
    * pre_tool_speech
    * settings
  * AgentToolsConfig Objects
    * integrations
  * ConversationInitWebhook Objects
    * has_secret
    * previous_secret_expires_at
  * PostCallWebhook Objects
    * has_secret
    * previous_secret_expires_at
  * AgentKnowledgeSourceSnapshot Objects
    * revision_number
    * follows_latest
  * AgentKnowledgeBaseConfig Objects
    * knowledge_sources
  * AgentContextConfig Objects
  * AgentLLMCustomConfigRedacted Objects
    * response_timeout_ms
  * AgentLLMTimeouts Objects
  * AgentVariablesConfig Objects
  * AgentConfig Objects
    * config_hash
    * mode
  * AgentCustomLLMTestResult Objects
    * status_code
    * streams_content
    * tools_sent
    * tool_calls_returned
    * ttft_ms
    * latency_ms
    * error
    * type
    * reason
  * AgentDataRetentionPolicy Objects
    * zero_data_retention
    * default_hours
    * min_hours
    * max_hours
  * AgentDataRetention Objects
    * agent_id
    * hours
    * effective_hours
    * policy
  * AgentDataRetentionUpdateResult Objects
    * agent_id
    * hours
    * effective_hours
    * policy
    * rescheduled_sessions
  * AgentDeployment Objects
    * action
    * version_number
    * previous_version_number
    * source
    * reason
  * AgentIntegrationAttachment Objects
    * pre_tool_speech
  * AgentPublishResult Objects
    * is_live
    * config
    * created
  * AgentVersionSummary Objects
    * is_live
  * AgentRollbackResult Objects
    * version
    * previous_version_number
    * changed
  * AgentSessionKeypadMenu Objects
  * SessionCampaign Objects
    * attempt
    * callback
  * AgentSessionInitWebhookIgnored Objects
    * path
    * reason
    * message
  * AgentSessionSilenceWindow Objects
    * started_at
    * ended_at
  * AgentSessionLlmModelRef Objects
  * AgentSessionMessageItem Objects
    * created_at
    * started_at
    * ended_at
    * interrupted
    * interrupted_by
  * AgentSessionToolCallItem Objects
    * transfer_id
  * AgentSessionTransferMessage Objects
    * created_at
    * started_at
    * ended_at
  * AgentSessionTransferItem Objects
    * sip_status
    * sip_reason
    * dial_status
    * decline_reason
    * consult_end_reason
    * transferred_call_ended_at
    * transferred_call_duration_seconds
    * transferred_call_end_reason
  * AgentSessionToolErrorDetail Objects
  * AgentSessionToolResultItem Objects
    * transfer_id
  * AgentSessionAnalysisResult Objects
    * error
    * transcript_incomplete
    * output_limit_reached
    * finished_at
  * AgentSessionLlmEndpointError Objects
  * AgentSessionLlmFallback Objects
  * AgentSessionEngineRef Objects
  * AgentSessionEngineFallback Objects
  * AgentSessionEngineRefusal Objects
  * AgentSessionLatencySummary Objects
    * eou_ms
    * llm_ms
    * tts_ms
    * voice_to_voice_ms
  * AgentSessionTurn Objects
  * AgentSession Objects
    * conversation_status
    * rejection_reason
    * rejection_detail
    * dial_sip_status
    * dial_sip_reason
    * answered_by
    * do_not_call_requested
    * callback_requested
    * callback_at
    * callback_time_stated
    * silence_duration_seconds
    * silence_saved_amount
    * deleted_at
    * campaign
    * overrides
    * init_webhook_ignored
    * silence_windows
    * engine_refusal
    * turns
  * AgentSessionDeleteOutcome Objects
    * outcome
  * AgentSessionDeleteResult Objects
    * results
  * AgentSessionListenToken Objects
  * AgentSessionTransferRecording Objects
  * AgentSessionSummary Objects
    * conversation_status
    * rejection_reason
    * rejection_detail
    * dial_sip_status
    * dial_sip_reason
    * answered_by
    * do_not_call_requested
    * callback_requested
    * callback_at
    * callback_time_stated
    * silence_duration_seconds
    * silence_saved_amount
    * deleted_at
    * campaign
  * AgentSessionToken Objects
  * AgentTemplateLocaleText Objects
  * AgentTemplateField Objects
    * key
  * AgentDisclosurePatch Objects
    * mode
    * text
    * voice_id
    * speed
    * audio_asset_id
  * AgentPromptPatch Objects
    * system_prompt
    * first_message_start
    * first_message_max_wait_ms
    * first_message_interruptible
    * disclosure
  * AgentBackgroundSoundPayload Objects
  * AgentVoicePatch Objects
    * voice_id
    * engine
    * live3_prompt
    * live3_fallback
    * effect
    * background_sound
  * AgentAsrPatch Objects
    * strict_language
  * AgentBackchannelPatch Objects
    * enabled
    * strength
  * AgentReengageStepPatch Objects
    * after_seconds
    * message
  * AgentReengageSchedulePatch Objects
    * first_seconds
    * interval_seconds
    * count
    * messages
  * AgentReengagePatch Objects
    * enabled
    * steps
    * exhausted_action
    * exhausted_after_seconds
    * schedule
  * AgentTransferPressKeysPatch Objects
    * enabled
    * instructions
  * AgentTransferDestinationPatch Objects
    * phone_number
    * sip_uri
    * post_dial_digits
    * headers
    * warm_briefing_type
    * warm_human_detection
    * warm_press_keys
    * warm_consult_uses_agent_settings
    * warm_connected_tone
    * warm_connected_announcement_mode
    * warm_connected_announcement_instructions
    * warm_connected_announcement_message
    * auth_username
    * auth_password
  * AgentVoicemailDetectionPatch Objects
    * enabled
    * action
    * message_mode
    * message
  * AgentOutboundPatch Objects
    * voicemail_detection
  * AgentEchoGuardPatch Objects
    * web_voice
    * phone_inbound
    * phone_outbound
  * AgentTurnDetectorPatch Objects
    * model
  * AgentConversationPatch Objects
    * interruption_sensitivity
    * backchannel
    * reengage
    * hangup_farewell_mode
    * hangup_farewell_message
    * echo_guard
    * turn_detector
  * PressKeysPatch Objects
    * enabled
  * SystemToolsPatch Objects
    * press_keys
  * AgentToolsPatch Objects
    * tool_ids
  * ConversationInitWebhookPayload Objects
    * secret
    * keep_previous_secret_for_seconds
    * timeout_seconds
  * PostCallWebhookPayload Objects
    * secret
    * keep_previous_secret_for_seconds
  * AgentWebhooksPatch Objects
    * conversation_init
    * post_call
  * AgentKnowledgeBasePatch Objects
    * enabled
    * knowledge_source_ids
  * AgentLLMCustomConfig Objects
    * api_key
    * headers
    * response_timeout_ms
  * AgentLLMParallelPayload Objects
    * kick_in_ms
  * AgentLLMFallbackModel Objects
    * custom
    * ttft_timeout_ms
    * total_timeout_ms
    * parallel
  * AgentLLMTimeoutsPayload Objects
    * ttft_timeout_ms
    * total_timeout_ms
  * AgentLLMFallback Objects
    * models
    * primary
  * AgentLLMPatch Objects
    * custom
    * fallback
  * TemplateConfig Objects
    * mode
    * variables
  * AgentTestSuccessCondition Objects
  * AgentTemplateTest Objects
  * AgentTemplateContent Objects
    * config
    * tests
  * AgentTemplate Objects
    * version
    * icon
    * languages
    * i18n
    * fields
    * content
  * AgentTemplateSummary Objects
    * version
    * icon
    * languages
    * i18n
  * AgentTestReferencedTool Objects
  * AgentTestParamMatcher Objects
  * AgentTestToolCallAssertion Objects
  * AgentTestSimulationAssertions Objects
  * AgentTestToolMock Objects
  * AgentTestToolMocks Objects
  * AgentTestSimulationContext Objects
  * AgentTestJudge Objects
    * model
    * reasoning_level
  * AgentTest Objects
    * folder_id
    * channel
    * judge
    * agent_ids
  * AgentTestRunPlatformFee Objects
    * rate_usd
    * amount_usd
  * AgentTestRunLLMCharge Objects
    * participant
    * amount_usd
  * AgentTestRunUsage Objects
    * cost_usd
    * platform_fee
    * llm
  * AgentTestToolCallRecord Objects
  * AgentTestSimulationResult Objects
  * AgentTestMockGap Objects
  * AgentTestBatchRun Objects
    * repeat_index
    * needs_review
    * judge
    * agent_reply
    * config_hash
    * channel
  * AgentTestBatch Objects
    * name
    * status
    * run_count
    * queued
    * running
    * errors
    * cancelled
    * pass_rate
    * cancelled_at
    * trigger_source
    * created_at
    * finished_at
    * runs
  * AgentTestBatchSummary Objects
    * name
    * status
    * run_count
    * queued
    * running
    * errors
    * cancelled
    * pass_rate
    * cancelled_at
    * trigger_source
    * created_at
    * finished_at
  * AgentTestRunModels Objects
    * agent
    * simulated_user
  * AgentTestSingleStepResult Objects
  * AgentTestSnapshot Objects
    * folder_id
    * channel
    * judge
  * AgentTestRun Objects
    * repeat_index
    * needs_review
    * judge
    * agent_reply
    * config_hash
    * channel
    * models
    * next_reply_result
    * tool_result
    * test_snapshot
  * AgentTestRunSummary Objects
    * repeat_index
    * needs_review
    * judge
  * AgentTestSettings Objects
    * workspace_id
    * judge
    * judge_is_default
  * AgentTestSummary Objects
    * folder_id
    * agent_ids
  * AgentTestTool Objects
    * id
    * provider_key
    * writes
    * has_own_mock
    * expects_response
    * available_on_phone
    * channels
  * ToolHeader Objects
    * value
    * has_secret
  * AgentToolPreToolSpeech Objects
    * message
  * AgentWebhookToolSigningStatus Objects
    * enabled
    * previous_secret_expires_at
  * AgentToolWarning Objects
    * code
    * parameters
  * AgentTool Objects
    * used_by
    * arguments
    * parameters
    * parameter_mode
    * pre_tool_speech
    * signing
    * warnings
  * AgentToolSigningSecret Objects
    * secret
  * AgentToolSummary Objects
    * used_by
  * AgentToolTestResult Objects
    * status_code
    * status_text
    * latency_ms
    * response_body
    * response_headers
    * response_truncated
    * error
  * AgentVersion Objects
    * is_live
    * config
  * AgentWidget Objects
    * avatar
  * WebhookSession Objects
    * callback_at
    * caller_number
    * batch_call_id
    * campaign
    * started_at
    * id
    * branch_id
    * conversation_started_at
    * conversation_ended_at
  * WebhookAnalysis Objects
    * output_limit_reached
  * CallAnalyzedEvent Objects
    * event_id
    * items
  * CallEndedEvent Objects
    * event_id
    * ended_reason
    * llm_endpoint_errors
    * engine_fallbacks
    * llm_fallbacks
  * InboundCall Objects
    * caller_number
    * dialed_number
    * call_sid
    * session_id
  * CallLlmFallbackEvent Objects
    * event_id
  * CallingWindow Objects
    * end
  * CallingHours Objects
    * timezone
    * contact_timezone
    * excluded_dates
  * CampaignRetry Objects
    * after_seconds
  * CampaignNextCall Objects
    * at
    * callback
    * reason
    * timezone
  * Campaign Objects
    * outcomes_judging
    * pause_reason
    * stop_reason
    * next_call
  * CampaignCall Objects
    * voicemail_message_left
  * CampaignContactOutcome Objects
    * id
    * name
  * CampaignContactAnalysis Objects
  * CampaignContact Objects
    * resolved_timezone
    * next_attempt_at
    * outcome
    * fields
  * CampaignContactSummary Objects
    * resolved_timezone
    * next_attempt_at
    * outcome
    * fields
  * CampaignContactRejection Objects
    * index
    * contact_id
    * variables
  * CampaignOutcomesOutdated Objects
    * calls
    * rate_usd
    * amount_usd
  * CampaignCallResultCount Objects
    * result
  * CampaignAttemptCount Objects
    * attempt
    * conversations
  * CampaignHourCount Objects
    * hour
    * conversations
  * CampaignFunnelCounts Objects
    * steps
  * CampaignOutcomeCounts Objects
    * other
    * do_not_call
    * outdated
  * CampaignNotAnsweredCount Objects
    * called
  * CampaignReport Objects
    * called
    * answered
    * call_results
    * calls_by_attempt
    * calls_by_hour
    * analysis_fields
    * not_answered
  * DoNotCallAddResult Objects
    * added
    * already_listed
    * invalid
  * DoNotCallEntry Objects
    * phone_number
    * source
    * session_id
    * created_by
    * created_at
  * DoNotCallRemoveResult Objects
    * removed
    * not_listed
    * invalid
  * IntegrationCredential Objects
  * IntegrationOption Objects
  * KnowledgeSource Objects
    * folder_id
    * revision_number
    * source_url
    * last_fetched_at
    * refresh_frequency
    * next_refresh_at
    * refresh_error
    * content
  * KnowledgeSourceSummary Objects
    * folder_id
    * revision_number
    * source_url
    * last_fetched_at
    * refresh_frequency
    * next_refresh_at
    * refresh_error
  * LLMTokenRates Objects
    * input
    * cache_read
    * cache_write_5m
    * output
  * LLMLongContextRates Objects
    * over_prompt_tokens
  * LLMTestJudgeLevel Objects
    * default
  * LLMTestJudge Objects
    * reasoning_levels
  * LLMModel Objects
    * id
    * included_in_conversation_rate
    * usd_per_million_tokens
    * long_context
    * reference_latency_ms
    * max_system_prompt_tokens
    * test_judge
  * PhoneCallDialFinishedEvent Objects
    * event_id
    * answered_by
  * WhatsAppSettings Objects
    * calling_enabled
    * messaging_enabled
    * audio_reply_enabled
    * typing_indicator_enabled
  * PhoneNumber Objects
    * phone_number
    * agent_id
    * transfer_caller_id
    * cold_transfer_use_original_caller
    * cold_transfer_use_original_caller_effective
    * caller_id_sync_status
    * caller_id_sync_error
    * status_reason
    * unpaid_release_at
    * status_detail
    * supports_outbound
    * termination_uri
    * inbound_auth_username
    * inbound_allowed_addresses
    * termination_transport
    * termination_auth_username
    * termination_headers
    * whatsapp_phone_number_id
    * whatsapp_account_id
    * whatsapp_settings
    * sip_origination_uri
  * PhoneNumberSummary Objects
    * phone_number
    * agent_id
    * transfer_caller_id
    * caller_id_sync_status
    * caller_id_sync_error
    * status_reason
    * unpaid_release_at
    * status_detail
    * supports_outbound
    * termination_uri
    * inbound_auth_username
    * inbound_allowed_addresses
    * termination_transport
    * termination_auth_username
    * termination_headers
    * whatsapp_phone_number_id
    * whatsapp_account_id
    * whatsapp_settings
    * sip_origination_uri
  * WhatsAppAccount Objects
    * waba_id
    * meta_app_id
    * display_name
    * status
    * status_detail
    * webhook_callback_url
    * webhook_verify_token
    * webhook_verified_at
    * phone_numbers
    * WebhookPayload
  * fishaudio.types.agents.params
  * AgentAsrPatchParam Objects
    * strict_language
  * AgentDisclosurePatchParam Objects
    * mode
    * text
    * voice_id
    * speed
    * audio_asset_id
  * AgentPromptPatchParam Objects
    * system_prompt
    * first_message_start
    * first_message_max_wait_ms
    * first_message_interruptible
    * disclosure
  * AgentBackgroundSoundParam Objects
  * AgentVoicePatchParam Objects
    * voice_id
    * engine
    * live3_prompt
    * live3_fallback
    * effect
    * background_sound
  * AgentBackchannelPatchParam Objects
    * enabled
    * strength
  * AgentReengageStepPatchParam Objects
    * after_seconds
    * message
  * AgentReengageSchedulePatchParam Objects
    * first_seconds
    * interval_seconds
    * count
    * messages
  * AgentReengagePatchParam Objects
    * enabled
    * steps
    * exhausted_action
    * exhausted_after_seconds
    * schedule
  * AgentTransferPressKeysPatchParam Objects
    * enabled
    * instructions
  * AgentTransferDestinationPatchParam Objects
    * phone_number
    * sip_uri
    * post_dial_digits
    * headers
    * warm_briefing_type
    * warm_human_detection
    * warm_press_keys
    * warm_consult_uses_agent_settings
    * warm_connected_tone
    * warm_connected_announcement_mode
    * warm_connected_announcement_instructions
    * warm_connected_announcement_message
    * auth_username
    * auth_password
  * AgentVoicemailDetectionPatchParam Objects
    * enabled
    * action
    * message_mode
    * message
  * AgentOutboundPatchParam Objects
    * voicemail_detection
  * AgentEchoGuardPatchParam Objects
    * web_voice
    * phone_inbound
    * phone_outbound
  * AgentTurnDetectorPatchParam Objects
    * model
  * AgentConversationPatchParam Objects
    * interruption_sensitivity
    * backchannel
    * reengage
    * hangup_farewell_mode
    * hangup_farewell_message
    * echo_guard
    * turn_detector
  * PressKeysPatchParam Objects
    * enabled
  * SystemToolsPatchParam Objects
    * press_keys
  * AgentToolsPatchParam Objects
    * tool_ids
  * ConversationInitWebhookParam Objects
    * secret
    * keep_previous_secret_for_seconds
    * timeout_seconds
  * PostCallWebhookParam Objects
    * secret
    * keep_previous_secret_for_seconds
  * AgentWebhooksPatchParam Objects
    * conversation_init
    * post_call
  * AgentKnowledgeBasePatchParam Objects
    * enabled
    * knowledge_source_ids
  * AgentLLMCustomConfigParam Objects
    * api_key
    * headers
    * response_timeout_ms
  * AgentLLMParallelParam Objects
    * kick_in_ms
  * AgentLLMFallbackModelParam Objects
    * custom
    * ttft_timeout_ms
    * total_timeout_ms
    * parallel
  * AgentLLMTimeoutsParam Objects
    * ttft_timeout_ms
    * total_timeout_ms
  * AgentLLMFallbackParam Objects
    * models
    * primary
  * AgentLLMPatchParam Objects
    * custom
    * fallback
  * AgentConfigPatchParam Objects
    * mode
    * variables
  * AgentCreateTemplateParam Objects
    * key
    * version
    * language
    * fields
  * AgentImageAvatarParam Objects
    * url
  * AgentIntegrationPreToolSpeechParam Objects
  * AgentOrbAvatarParam Objects
    * color_1
    * color_2
  * AgentSessionContextParam Objects
    * current_time
  * AgentSessionToolsOverridesParam Objects
  * AgentSessionOverridesParam Objects
    * prompt
    * first_message
    * first_message_prompt
    * first_message_start
    * first_message_max_wait_ms
    * first_message_interruptible
    * system_prompt
    * voice_id
    * language
    * conversation
  * AgentTestJudgeParam Objects
    * model
    * reasoning_level
  * AgentTestReferencedToolParam Objects
  * AgentTestSuccessConditionParam Objects
  * AgentTestParamMatcherParam Objects
  * AgentTestToolCallAssertionParam Objects
  * AgentTestSimulationAssertionsParam Objects
  * AgentTestToolMockParam Objects
  * AgentTestToolMocksParam Objects
  * AgentTestSimulationContextParam Objects
  * AgentToolPreToolSpeechParam Objects
    * message
  * CallingWindowParam Objects
    * end
  * CallingHoursParam Objects
    * timezone
    * contact_timezone
    * excluded_dates
  * CampaignContactInputParam Objects
    * to_number
    * metadata
    * timezone
    * start_at
  * CampaignOutcomeInputParam Objects
    * id
    * name
    * prompt
  * CampaignFunnelInputParam Objects
    * steps
  * CampaignOutcomesInputParam Objects
    * funnels
    * others
  * CampaignRetryParam Objects
    * after_seconds
  * ToolHeaderInputParam Objects
    * value
  * WhatsAppSettingsParam Objects
    * calling_enabled
    * messaging_enabled
    * audio_reply_enabled
    * typing_indicator_enabled
    * AgentSessionAsrOverridesParam
    * AgentLLMCustomParam
    * AgentLLMFallbackModelPayloadParam
    * AgentLLMFallbackPayloadParam
    * AgentSessionLlmOverridesParam
  * fishaudio.types.agents
  * fishaudio.types.duplex
  * DuplexAudioConfig Objects
  * DuplexVoice Objects
  * DuplexTurns Objects
  * DuplexBackchannel Objects
  * DuplexPlayback Objects
  * DuplexLimits Objects
  * DuplexTextRules Objects
  * DuplexStartedAudio Objects
  * DuplexNoiseCancellation Objects
  * DuplexAgentSnapshot Objects
  * DuplexSessionStartedEvent Objects
  * DuplexAudioEvent Objects
  * DuplexTurnEagerEvent Objects
  * DuplexTurnResumedEvent Objects
  * DuplexTurnCommittedEvent Objects
  * DuplexTurnDroppedEvent Objects
  * DuplexTurnBackchannelEvent Objects
  * DuplexTurnInterimEvent Objects
  * DuplexTurnSpeechStartedEvent Objects
  * DuplexTurnSpeechEndedEvent Objects
  * DuplexReplyStartedEvent Objects
  * DuplexReplyProgressEvent Objects
  * DuplexReplyInterruptedEvent Objects
  * DuplexReplyDoneEvent Objects
  * DuplexAgentSpeechEvent Objects
  * DuplexSessionEndingEvent Objects
  * DuplexErrorEvent Objects
  * DuplexUnknownEvent Objects
    * DuplexEvent
  * fishaudio.types.shared
  * PaginatedResponse Objects
    * warn_if_deprecated_model
    * warn_if_no_asr_model
  * fishaudio.types.auth
  * EphemeralToken Objects
    * headers
  * fishaudio.types.voices
  * Sample Objects
  * Author Objects
  * Voice Objects
  * fishaudio.types.asr_realtime
  * ASRTurnDetection Objects
  * ASRResults Objects
  * ASRContextItem Objects
  * ASRContext Objects
  * ASRRealtimeConfig Objects
  * ASRFinalizeEvent Objects
  * ASRAgentSpeakingEvent Objects
  * ASRContextAddEvent Objects
  * ASRConfigureEvent Objects
  * ASRKeepaliveEvent Objects
  * ASRWord Objects
  * ASRDraftSpeakerTurn Objects
  * ASREagerSpeakerTurn Objects
  * ASRCommittedSpeakerTurn Objects
  * ASRSessionStartedEvent Objects
  * ASRSpeechStartEvent Objects
  * ASRUserTurnTakenEvent Objects
  * ASRDraftEvent Objects
  * ASREagerEndOfTurnEvent Objects
  * ASRTurnResumedEvent Objects
  * ASRUserBackchannelEvent Objects
  * ASRCommittedEvent Objects
  * ASRVadEvent Objects
  * ASREotProbEvent Objects
  * ASRConfiguredEvent Objects
  * ASRProgressEvent Objects
  * ASRErrorEvent Objects
  * ASRSessionStats Objects
  * ASRSessionDoneEvent Objects
  * fishaudio.types.tts
  * ReferenceAudio Objects
  * Prosody Objects
    * from_speed_override
  * TTSConfig Objects
  * TTSRequest Objects
  * StartEvent Objects
  * TextEvent Objects
  * FlushEvent Objects
  * CloseEvent Objects
  * TTSTimestampSegment Objects
  * TTSAlignment Objects
  * TTSTimestampEvent Objects
    * segments
  * TTSTimestampResult Objects
    * headers
  * fishaudio.types.asr
  * ASRSegment Objects
  * SpeakerTurn Objects
  * ASRResponse Objects
    * duration
    * headers
  * fishaudio.types.account
  * Credits Objects
  * Package Objects
  * BillingUsagePricingBasis Objects
  * BillingUsageSummary Objects
  * BillingUsageItem Objects
  * BillingUsageDay Objects
  * BillingUsage Objects



Reference

# Types

Copy pageCopy page

Copy pageCopy page

# fishaudio.types.agents.responses

What the methods of `client.agents` return.

## AgentOrbAvatar Objects
    
    
    class AgentOrbAvatar(APIModel)
    

#### color_1

Primary orb gradient color as a 6-digit hex value (e.g. `7cc4ff`).

#### color_2

Secondary orb gradient color as a 6-digit hex value (e.g. `0a3f8f`).

## AgentImageAvatar Objects
    
    
    class AgentImageAvatar(APIModel)
    

#### url

HTTPS image URL displayed in place of the default avatar (`https://` only, no embedded credentials or whitespace, up to 2,048 characters).

## AgentTemplateRef Objects
    
    
    class AgentTemplateRef(APIModel)
    

Where an agent came from: the template and the template revision.

#### key

Identifier of the template the agent was created from.

#### version

Template revision the agent was created from.

## Agent Objects
    
    
    class Agent(APIModel)
    

#### publication_state

`live` once at least one version is published; `draft` agents cannot take sessions yet.

#### restrict_origins

Whether public access is limited to `allowed_origins`. When false, any origin can start a public session.

#### overrides_allowed

What a visitor without an API key may override when the agent is public: `voice_id` lets it pick the voice (`overrides.voice.voice_id`), `language` the language (`overrides.voice.speaking_language`). Sessions created with an API key are not limited by this list. `first_message`, `system_prompt`, `asr.model` and `llm.fallback` are deprecated: still accepted and returned, they no longer do anything.

#### avatar

Custom avatar for the agent: either a two-color gradient orb or an HTTPS image URL. Null when using the built-in default avatar.

#### template

The template this agent was created from, and which version of it. This is a record only: the agent is not kept in sync with later changes to the template. Null when the agent was not created from a template. Set when the agent is created and cannot be changed afterwards.

## AgentDisclosureConfig Objects
    
    
    class AgentDisclosureConfig(APIModel)
    

#### mode

`off` (default): no notice. `text`: the agent says `text`. `audio`: the clip named by `audio_asset_id` is played.

#### text

With `mode` `text`, the words the agent says. With `mode` `audio`, what the clip says, which is what the transcript shows. Takes `{{variables}}` like `first_message`. Required when `mode` is `text` or `audio`. Up to 2,000 characters.

#### voice_id

`text` mode: the voice the notice is said in. A Voice Library voice or one of your clones by id, or one of the live3 speech model’s own voices by its lowercase name (clara, nora, owen, marco, milo, jonah, harper, patricia, maddie, ethan, tyler, brianna), whatever `voice.engine` is: the notice is then said in that voice’s Voice Library counterpart. `null` (default): the agent’s voice. An id your workspace cannot use is rejected with 422, as `voice.voice_id` is, when the notice starts to use it.

#### speed

`text` mode: speaking rate of the notice, 0.5 to 2.0. It takes the place of `voice.speed` for the notice, it does not multiply it. `null` (default): `voice.speed`.

#### audio_asset_id

`audio` mode: the id of a clip uploaded through `POST /v1/agent/disclosure-clips`. Required when `mode` is `audio`. If the clip is deleted, the agent says no notice until another clip is set.

## AgentPromptConfigView Objects
    
    
    class AgentPromptConfigView(APIModel)
    

The prompt section as a read returns it: the opener’s interruption choice is always `true` or `false`. Nothing is stored for it (a stored `null` and a row from before the field both read `true`), so a write and the config hash are untouched.

#### first_message_start

When the opener plays. `agent_first` (default): the agent speaks as soon as the call connects. `wait_for_caller`: the agent waits for the caller to speak first and plays the opener anyway once `first_message_max_wait_ms` has passed. `wait_for_caller` needs a `fixed` or `prompt` opener: with `first_message_mode` `off` the write is rejected with 422, and the stored values stay as they were. With a `fixed` opener the agent speaks after the caller does, or when the wait runs out; with a `prompt` opener it answers what the caller said first.

#### first_message_max_wait_ms

Milliseconds (1000-5000, default 3000) a `wait_for_caller` agent waits before it speaks anyway. Stored but has no effect while `first_message_start` is `agent_first`.

#### first_message_interruptible

Whether the caller can cut the opener off. `true`: interruptible. `false`: protected, the opener always plays to the end and what the caller says meanwhile is dropped, not answered afterwards. `null` or omitted (default): interruptible, the same as `true`. It does not follow `conversation.interruptible`. Reads always return `true` or `false`.

#### disclosure

A notice the agent says before its opening line on voice conversations, for example that the call is recorded or that the caller is talking to an AI. It is said word for word and cannot be interrupted: what the caller says over it is dropped and not answered afterwards. With `first_message_start` `wait_for_caller` it is said right before the opening line, once the wait is over. Text conversations do not send it. Patched field by field: a field left out keeps its value, and every field stays stored when `mode` changes.

## AgentVoiceConfig Objects
    
    
    class AgentVoiceConfig(APIModel)
    

The voice section as the public API reads it: without the console-only sentence buffering switch, live-3 playout and live-3 self-ASR model.

#### voice_id

The agent’s voice: a Voice Library voice or one of your clones by id, or with engine live3 one of the speech model’s own voices by its lowercase name (clara, nora, owen, marco, milo, jonah, harper, patricia, and for the DT situation maddie, ethan, tyler, brianna). A name is rejected while the engine is fish_tts. When a session of an agent on one of the names runs on Fish TTS (a language other than English, or the speech model unavailable), it speaks a Voice Library counterpart of that voice. An id your workspace cannot use is rejected with 422 when it is set: one that is not in the Voice Library, is private to another workspace, was taken down, or is not a trained text-to-speech voice.

#### engine

Speech engine. live3 (the default for new agents) puts the Fish full-duplex speech model on the call: it listens while it speaks and takes turns on its own. It speaks English, and in a Voice Library voice or a clone also Japanese, Chinese, Korean, Spanish, French, German and Portuguese (ja, zh, ko, es, fr, de, pt). The speech model’s own voices are English: an agent on one of them runs sessions in another language on fish_tts, and so does every agent for a session in a language outside these eight. fish_tts speaks the model’s text through Fish TTS in the agent’s voice, and is what agents from before the engine existed run. While the engine is live3, speech recognition is managed automatically by the platform, and switching to live3 turns asr.multilingual on unless the same patch sets it. An agent still on the default voice also starts on the speech model’s voice Clara at the switch, unless it had one of the speech model’s voices before or the same patch picks a voice. An agent with a voice of its own keeps speaking it.

#### live3_prompt

live3 only. The situation the speech model speaks in: P2 (phone support), DT (drive-thru) or AIR (airline). Empty: the default. Ignored on fish_tts.

#### live3_fallback

live3 only. What happens to a session live3 cannot speak. fish_tts (default): the session runs on Fish TTS in the agent’s voice, and the session lists why in engine_fallbacks. none: no Fish TTS. What can be known before the call is refused with 422: publishing, making an older version live, or creating a session (web or outbound call, the console test call too), when the language is not one live3 speaks (en, ja, zh, ko, es, fr, de, pt), when one of the speech model’s own voices meets a language other than English, or when the agent’s voice is not a Voice Library voice or clone the team can use. A session’s overrides are checked the same way, once laid over the config. Draft saves are not checked. An inbound call’s conversation-init webhook voice override that live3 cannot run is left out, and the call runs on the agent’s own voice and language. A session live3 still cannot run (an inbound call, or a voice the engine refuses when the call starts) ends with conversation_status error and end_reason internal_error, and the session’s engine_refusal says why. Ignored on fish_tts.

#### effect

How the agent’s voice sounds on web calls (the console test call, the widget, the SDK). none (default): the clean voice. phone: a handset line, the 300 to 3400 Hz band with the codec’s grain. intercom: a small overdriven speaker, as at a drive-thru order post or a door intercom. Phone and WhatsApp calls already sound like a line and ignore it.

#### background_sound

A looping ambience the worker mixes under the agent’s voice. volume is the ambience’s gain relative to the agent’s voice, 0–1 (default 0.15). custom_asset_id names an uploaded clip (POST /agent/background-sounds) and is required with preset “custom”, refused otherwise. Replaces the whole object; null resets to off.

## AgentAsrConfig Objects
    
    
    class AgentAsrConfig(APIModel)
    

The asr section as the public API reads it: without the console-only noise cancellation and speaker label switches.

#### strict_language

Enforces voice.speaking_language whatever multilingual says: speech recognized as another language reaches the agent as [unintelligible speech]. Language is detected per utterance, so a short or heavily accented phrase in the speaking language can occasionally be detected as another language and replaced too. With deepgram:nova-3, speech in another language is usually not transcribed at all. Only enable it when you explicitly need to stop the agent from understanding other languages.

## AgentBackchannelConfig Objects
    
    
    class AgentBackchannelConfig(APIModel)
    

The agent’s own backchannels, on a speech engine that makes them. Named for what the agent does, not for the engine, so the next engine that backchannels reads the same object.

#### enabled

Whether the agent backchannels. Default true. false turns them off: the agent may still add one now and then, and the first sound after the caller stops can come a little later.

#### strength

How readily the agent backchannels, a whole number from 1 (rarely) to 10 (at nearly every pause). null (default): the speech engine’s own setting, 6 on live3. Send null to go back to it. Not used while enabled is false.

## AgentReengageStep Objects
    
    
    class AgentReengageStep(APIModel)
    

One follow-up while the caller stays silent.

#### after_seconds

Seconds of silence, counted from the end of what the agent last said, before this follow-up, 3 to 600 seconds.

#### message

Text the agent says word for word as this follow-up, at most 500 characters. `{{variable}}` placeholders are filled in for each session. "" (default) lets the agent word the follow-up itself.

## AgentReengageConfig Objects
    
    
    class AgentReengageConfig(APIModel)
    

Silence follow-ups. The defaults are the legacy values, what the runtime did before the object existed, so a stored config without it keeps that behavior. New agents are created with NEW_AGENT_REENGAGE. The default factories keep the legacy values out of the public schema.

#### enabled

Whether the agent follows up when the caller stays silent (default false). `steps` sets when and what it says. Turning this off keeps the steps.

#### steps

The follow-ups the agent makes while the caller stays silent, in order, 1 to 10 steps. Used only while `enabled` is true. A new agent starts with two steps, after 8 and 10 seconds. When the caller speaks, the sequence starts over from the first step. Agents created before these settings existed keep their earlier behavior until changed: follow-ups after 5 and 10 seconds, then a hangup 10 seconds later.

#### exhausted_action

What happens when the last follow-up goes unanswered. `wait` (what a new agent starts with): the agent stays quiet until hangup_after_seconds ends the call. `hangup`: the agent hangs up after `exhausted_after_seconds` more seconds of silence. hangup_farewell_mode applies to either hangup. Agents created before this setting existed are on `hangup` until changed.

#### exhausted_after_seconds

Seconds of silence after the last follow-up before the agent hangs up, 3 to 600 seconds (default 10). Used only when `exhausted_action` is `hangup`.

## AgentTransferPressKeys Objects
    
    
    class AgentTransferPressKeys(APIModel)
    

#### enabled

When true, on the call to this destination the agent can press phone keys to get through the menu (`_press_keys`), and stay silent while the menu or a hold message plays (`_skip_turn`), before it briefs the person who answers. It works the same whether the caller’s own call is inbound or outbound, and does not depend on `tools.system_tools.press_keys`.

#### instructions

How to get through this number’s phone menu, written for the agent, such as `Press 2 for billing, then enter extension 204.` Optional, at most 500 characters. `{{variable}}` placeholders are filled in for each session. Without it the agent picks keys from the destination’s label and description and from what the caller asked for. Used only while enabled is true, and kept when it is false.

## AgentTransferDestination Objects
    
    
    class AgentTransferDestination(APIModel)
    

#### phone_number

Destination in E.164, for type `phone`. Calls through a number bought on the platform can only be transferred to the supported countries. A number in another country is dialed by your own carrier, so it needs an imported SIP number: any imported number for a cold transfer, one with termination configured for a warm transfer. Without such a number in the team the write is rejected. On a call through any other number the destination is left out, and the agent cannot transfer to it.

#### sip_uri

Destination for type `sip`: the SIP address to transfer the call to, written `sip:user@host[:port][;transport=udp|tcp|tls]`, for example `sip:support@pbx.example.com`. The host must be a public domain name or IP address, and a `sips:` URI uses TLS. The URI holds only the address, in at most 512 characters: a password, headers or any other parameter is rejected, so use `auth_username` and `auth_password` for credentials and `headers` for SIP headers. Dynamic variables are not supported in the URI.

#### post_dial_digits

Keys pressed once the destination answers, to reach an extension behind a main number or to get through a fixed phone menu, such as `204` or `ww1w204#`. Optional, for `phone` and `sip` destinations. Allowed: `0-9`, `*`, `#`, `w` (a half-second pause) and `W` (a one-second pause), at most 32 of them. A custom dynamic variable such as `{{extension}}` is filled in for each session; system variables are not supported. The value as written, variables included, is at most 100 characters and holds at most 4 variables, each occurrence of a repeated variable counted. When a session has no usable value for it (missing, empty, or not keys once filled in), a transfer to this destination is refused on that session and the agent tells the caller; with `variables.on_missing` set to `reject`, a missing value refuses the session like any other variable. Pressed on warm transfers only: a cold transfer saves it but presses nothing. With `warm_human_detection` on, and always for `direct`, the transfer counts as answered only once a person speaks after the keys: see `warm_human_detection`. Do not put sensitive values in it, because it travels with the call setup. Empty or absent means no keys.

#### headers

SIP destinations only: custom SIP headers sent with the transferred call, as an object of header names and values, up to 20. A name starts with `X-` followed by letters, digits and hyphens, at most 64 characters in all, or is `User-to-User`. Names are not case-sensitive and `X-Fish-` names are reserved for headers the platform adds itself. A value is 1 to 1024 printable ASCII characters (128 for `User-to-User`) and can contain dynamic variables such as `{{customer_id}}`, filled in when the session starts. When a value cannot be filled in for a call, for example because a variable has no value and no default, the destination is left out of that call. A warm transfer sends the headers on the call the agent places to the destination. A cold transfer hands them to the caller’s carrier, which decides whether to pass them on.

#### warm_briefing_type

How `warm_briefing_instructions` is used. Applies to warm transfers whose warm_connect is `confirm` or `briefing`, and is ignored for cold transfers and `direct`. `prompt` (the default): the instructions guide the agent, which words the briefing itself and adds what it knows about the call. `fixed`: the instructions, with `{{variable}}` placeholders filled in, are exactly what the agent says to the person who answers, with nothing added. With `briefing`, the caller is connected once it is said. With `confirm`, the agent then waits for the person’s answer and can still tell them more about the call if they ask. When `warm_briefing_instructions` is empty, or only whitespace once placeholders are filled in, `fixed` works like `prompt`. With `warm_press_keys` on and `warm_human_detection` off, the agent first gets through the phone menu and says the instructions once a person answers.

#### warm_human_detection

Applies to warm transfers whose warm_connect is `confirm` or `briefing`, and is ignored for cold transfers and `direct`. When true, once the destination answers, the agent stays silent until the other side speaks, then classifies the pickup. A person is briefed as usual. Voicemail or an IVR (phone menu) ends the transfer as failed. A hold queue or silence keeps the agent waiting until `warm_confirm_timeout_seconds` ends the attempt as unreachable. With `post_dial_digits` set, the main number answers first, so the transfer counts as answered only once a person speaks after the keys: hold messages and ringing before that keep the agent silent and waiting. `warm_ring_timeout_seconds`, counted from the dial, bounds that wait and ends it as no answer; `warm_confirm_timeout_seconds` starts when the person speaks. A `direct` destination with `post_dial_digits` always waits this way, then joins the caller once the person has spoken and paused for 1.5 seconds without saying more. If the person keeps talking, the caller is joined about 3 seconds after the person is first heard, once what they said so far has been checked (up to about 3 seconds more). Voicemail or an IVR recognized while it waits fails the transfer instead. A failed transfer follows `on_failure`. Leave it off for destinations whose people are only reachable through a phone menu, because the menu stops the transfer.

#### warm_press_keys

Beta. Key presses on the call in which the agent reaches this destination, for a number that an automated phone menu answers before a person does. Applies to warm transfers whose warm_connect is `confirm` or `briefing`, and is ignored for cold transfers and `direct`. It has no effect while warm_human_detection is true, because that setting ends the transfer when a phone menu answers. With warm_briefing_type `fixed`, the agent gets through the menu first and says `warm_briefing_instructions` word for word once a person answers, unless that text is empty or only whitespace once placeholders are filled in, in which case it words the briefing itself as with `prompt`. The time spent in the menu counts toward `warm_confirm_timeout_seconds`, so such a destination usually needs a longer one. Absent means off. The list of destinations is replaced as a whole, so a destination sent without the field has it off.

#### warm_consult_uses_agent_settings

Compatibility option for warm transfers whose warm_connect is `confirm` or `briefing`, ignored for cold transfers and `direct`. Absent or true (recommended): on the call in which the agent briefs the destination, the agent uses the same turn-taking (response timing: `eagerness`, `response_wait_ms` and `response_max_wait_ms`), interruption (`interruption_sensitivity` and `interruption_ignore_phrases`) and language (`voice.speaking_language`) settings as on the call with the caller. False: that call keeps the older fixed behavior. Destinations that existed before this setting were set to false so their behavior did not change. Either way the destination can interrupt the agent on that call, whatever `interruptible` is set to, except while the agent says `warm_briefing_instructions` word for word under warm_briefing_type `fixed`; talking over that line does not stop it. A destination sent without the field keeps the value of the existing destination it replaces (same label, else a renamed one with the same phone number or SIP URI) and is true when it is new. Send true to switch a destination to the agent’s settings.

#### warm_connected_tone

Warm transfers only (all three `warm_connect` options), ignored for cold transfers. When true, the caller and the person at the destination both hear a built-in tone of about one second the moment the destination is connected into the caller’s call. Independent of `warm_connected_announcement_mode`: both can be on, and then the tone plays first and the announcement follows. Default false: no tone. Kept when the transfer is switched to cold, and has no effect there.

#### warm_connected_announcement_mode

Warm transfers only (all three `warm_connect` options), ignored for cold transfers. A line the agent says, in its own voice, to the caller and the person at the destination right after they are connected, played once and not interruptible, after which the agent leaves. Independent of `warm_connected_tone`: when both are on, the tone plays first and this line follows. `off` (default): no line. `generated`: the agent writes one short line in the caller’s language telling both sides who they are connected with and why, starting when the transfer starts; `warm_connected_announcement_instructions` can replace what the line says. `fixed`: the agent says `warm_connected_announcement_message` word for word. The line plays only once its voice is ready, and nothing replaces it: when they connect it is checked once, and with `warm_connected_tone` on it is checked again when the tone ends, so a line that becomes ready during the tone still follows it. Not ready by then (not yet written, or its voice failed): only the tone plays if `warm_connected_tone` is on, otherwise nothing plays. A value outside these three is rejected. Kept when the transfer is switched to cold, and has no effect there.

#### warm_connected_announcement_instructions

Used when `warm_connected_announcement_mode` is `generated`: optional instructions for what the line says, for example “Call them our billing team.” They replace the default instructions about what to say (who the caller is connected with, about what); the rules stay the same: one short sentence, in the caller’s language, no greeting or question. Empty (default) uses the default instructions. At most 500 characters (counted in UTF-16 code units; most emoji count as two), with surrounding whitespace removed. It can contain dynamic variables such as `{{team_name}}`, filled in when the session starts, and an unknown `{{system.*}}` variable is rejected. Stored apart from `warm_connected_announcement_message` and kept when the mode changes; no effect on cold transfers.

#### warm_connected_announcement_message

Used when `warm_connected_announcement_mode` is `fixed`: the line the agent says word for word to the caller and the destination when they are connected, at most 500 characters (counted in UTF-16 code units; most emoji count as two), with surrounding whitespace removed. It can contain dynamic variables such as `{{team_name}}`, filled in when the session starts, and an unknown `{{system.*}}` variable is rejected. A line that is empty once filled in plays nothing, as if the mode were `off`. Stored apart from `warm_connected_announcement_instructions` and kept when the mode changes; no effect on cold transfers.

#### auth_username

SIP destinations in `warm` mode only: the digest username the destination’s SIP server asks for. The agent places the call to a warm destination itself and answers the server’s 401 or 407 challenge with this username and the stored password. A response that carries it means a password is stored. A `cold` destination sent with it is rejected: a cold transfer hands the call to the caller’s carrier, which dials the destination and never has the credentials. Send null or an empty string to remove the credentials. A destination sent without the field keeps the credentials of the existing destination it replaces (same label, else a renamed one with the same SIP URI) while it stays a warm SIP destination on the same host and port, and loses them otherwise.

## AgentOutboundVoicemailConfig Objects
    
    
    class AgentOutboundVoicemailConfig(APIModel)
    

Deprecated (2026-09-07): answering-machine detection was removed from the call runtime, so voicemail actions never fire. The node is still accepted and stored so existing configs and API callers keep working; the worker no longer receives it.

## AgentVoicemailDetectionConfig Objects
    
    
    class AgentVoicemailDetectionConfig(APIModel)
    

Voicemail detection on outbound phone calls, off by default.

#### enabled

Whether the agent detects voicemail on outbound phone calls. Default false.

#### action

What the agent does when the call reaches voicemail. `hang_up` (default) ends the call without leaving a message. `leave_message` waits for the greeting to finish, leaves a message and then ends the call. `message_mode` sets how the message is made.

#### message_mode

How the voicemail message is made. It only matters when `action` is `leave_message`. With `generated` the agent’s model writes a short message when the voicemail is recognized, and follows what the system prompt says to leave on a voicemail if it says anything. With `fixed` the agent says `message` word for word. A `fixed` mode with an empty `message` leaves a generated message. Omitted means `generated`, and a read leaves the field out at `generated`.

#### message

The message the agent says word for word in the `fixed` message_mode, at most 2000 characters. A `message` sent without `message_mode: "fixed"` is stored but not said. `{{variable}}` placeholders are filled in for each call. On a call where one of them has no value, or where the text is blank once they are filled in, the agent hangs up without leaving a message. Kept when `message_mode` is `generated` or `action` is `hang_up`. "" clears it, and an empty message is left out of what a read returns.

## AgentOutboundConfig Objects
    
    
    class AgentOutboundConfig(APIModel)
    

Settings for outbound phone calls. `voicemail_detection` is the one in use. `amd_enabled` and `voicemail` are deprecated (2026-09-07), kept for compatibility only, and no longer change call behavior.

#### voicemail_detection

Voicemail detection on outbound phone calls. When it is on and the call reaches a voicemail greeting, the agent does what `action` says. A call screener, a phone menu or a hold queue is not voicemail and does not trigger it. Inbound calls and web and API sessions ignore it.

## AgentKeypadMenu Objects
    
    
    class AgentKeypadMenu(APIModel)
    

Keypad menu for inbound phone calls. Before the agent’s first turn it speaks `prompt` in the agent’s voice, collects one key press (or, with `accept_speech`, the option’s value said aloud) and stores the chosen option’s `value` in the dynamic variable named by `variable`. The system prompt, first message, transfer texts, farewell and webhook tools can use `{{variable}}` to act on the choice. Outbound calls, web, API and test sessions skip the menu, and the variable renders from its default.

## AgentKeypadInput Objects
    
    
    class AgentKeypadInput(APIModel)
    

Keypad input for phone calls: digits the caller types during the conversation reach the agent as one user turn, ended by `terminator` or by a pause of `inter_digit_timeout_seconds` (`none`: the pause only).

## AgentEchoGuard Objects
    
    
    class AgentEchoGuard(APIModel)
    

Echo guard per call channel: true on, false off, null uses the default.

#### web_voice

Voice calls in a browser or app (web widget, SDK, test calls). Null uses the default (on).

#### phone_inbound

Inbound phone calls. Null uses the default (on).

#### phone_outbound

Outbound phone calls. Null uses the default (off).

## AgentTurnDetector Objects
    
    
    class AgentTurnDetector(APIModel)
    

#### model

The model that judges the end of the caller’s turn. `fish` is Fish Audio’s turn detection model. It waits for the end of the caller’s thought, so a caller who pauses between two sentences or between groups of digits is less often answered in the middle. `legacy` is the earlier model. It answers sooner after a sentence that sounds complete. The default is `fish`. An account whose agents ran the earlier model before this setting existed has `legacy` as its default, so they behave as they did. An agent that never set the model reads the default, and a new agent is created with it.

## AgentConversationConfig Objects
    
    
    class AgentConversationConfig(APIModel)
    

#### interruption_sensitivity

How much caller speech counts as an interruption while the agent speaks. With `low` the agent stops only for a firm, worded interjection and talks through background noise and short acknowledgements. `balanced` (default) interrupts on normal speech. With `high` the agent stops on the caller’s first word. With `immediate` the agent stops at the caller’s first sound, so backchannels such as “okay” and “yeah” stop it too, and it picks up where it stopped when the caller was only backchanneling or did not take the turn. `immediate` is only available to teams it has been enabled for, other teams get a 403 when they set it.

#### backchannel

The agent’s backchannels: a short “mm-hmm” or “okay” when the caller pauses. Applies to speech engines that backchannel, which is live3 today, and is ignored on the others.

#### reengage

Silence follow-ups: whether the agent speaks up while the caller stays silent, when, what it says, and what happens after the last follow-up.

#### hangup_farewell_mode

What the agent says before a silence hangup. `off` (default) hangs up without a word, `generated` says a short goodbye, `fixed` says hangup_farewell_message. A `fixed` mode with an empty message falls back to `generated`. If the caller speaks during the goodbye, the call goes on.

#### hangup_farewell_message

The goodbye said verbatim in the `fixed` hangup_farewell_mode, at most 500 characters. `{{variable}}` placeholders are filled in for each session. "" clears it.

#### echo_guard

Echo guard. For the first 3 seconds after the agent first starts talking in a call, the caller cannot interrupt it and anything the caller says while the agent is talking is not heard. This stops the agent’s own voice, echoing back from a speakerphone or laptop, from cutting it off. Per channel: true on, false off, null uses the default (on for web_voice and phone_inbound, off for phone_outbound).

#### turn_detector

Turn detector: how the agent decides the caller has finished speaking, so it can answer. Applies to agents whose `voice.engine` is `fish_tts`. It has no effect when `asr.model` is a Fish realtime model (`fish_audio:transcribe-stream-1` or `fish_audio:transcribe-stream-2`), which detects the end of the turn itself.

## AgentPressKeysConfig Objects
    
    
    class AgentPressKeysConfig(APIModel)
    

#### enabled

When true, the agent gets two tools on outbound phone calls. `_press_keys` presses phone keys to get through an automated phone menu, and `_skip_turn` stays silent for a turn while a menu or a hold message plays. An agent test on the `phone_outbound` channel has them as well. Inbound calls and web and API sessions ignore it.

## AgentSystemToolsConfig Objects
    
    
    class AgentSystemToolsConfig(APIModel)
    

#### press_keys

Beta. Key presses on outbound phone calls, for calls that reach an automated phone menu before a person.

## AgentIntegrationPreToolSpeech Objects
    
    
    class AgentIntegrationPreToolSpeech(APIModel)
    

An integration attachment’s setting, the same shape as a tool’s so both can grow the same options. No `static`: there is no line to say.

## AgentIntegration Objects
    
    
    class AgentIntegration(APIModel)
    

An integration connection mounted on the agent, as it was when it was mounted. Read-only here: mount and unmount through the connection.

#### connection_id

The integration connection this mount uses. Read the connection for its live status; a mount keeps listing a connection that has since failed or been revoked.

#### provider_key

Which provider the connection belongs to, e.g. `calcom`.

#### connection_name

The connection’s name when it was mounted (a rename refreshes it on the draft). Part of the mount snapshot, not a live read.

#### account_email

The provider account’s email when it was mounted. Part of the mount snapshot, not a live read.

#### enabled_tools

The provider tools the agent may call through this mount.

#### confirm_before_write

Whether the agent confirms with the caller before a tool that creates, changes or deletes something.

#### pre_tool_speech

Whether the agent says a short line while one of this mount’s tools runs. `off` is also what a mount made before the setting existed reads as.

#### settings

This mount’s overrides of the connection’s settings, as set when mounted. No credentials are stored here.

## AgentToolsConfig Objects
    
    
    class AgentToolsConfig(APIModel)
    

#### integrations

Integration connections mounted on the agent. Each item is the snapshot taken when the connection was mounted: it carries no credentials and no live status, so read the connection (`connection_id`) for its current status. A published version lists what was mounted when it was published. Read-only: config updates cannot change it.

## ConversationInitWebhook Objects
    
    
    class ConversationInitWebhook(APIModel)
    

#### has_secret

Whether a signing secret is configured; the value itself is never returned.

#### previous_secret_expires_at

Set while a rotated-out secret still signs as a second `v1`; absent otherwise.

## PostCallWebhook Objects
    
    
    class PostCallWebhook(APIModel)
    

#### has_secret

Whether a signing secret is configured; the value itself is never returned.

#### previous_secret_expires_at

Set while a rotated-out secret still signs as a second `v1`; absent otherwise.

## AgentKnowledgeSourceSnapshot Objects
    
    
    class AgentKnowledgeSourceSnapshot(APIModel)
    

#### revision_number

The revision this config pins. On the draft it is the source’s current revision as of the last save; on a published version it is the revision frozen at publish time.

#### follows_latest

True for a source imported from a web page whose `refresh_frequency` was `daily` or `weekly` when this config was saved. Sessions of this config then use the source’s newest revision, not `revision_number`: a page that was refreshed needs no publish. A session keeps the revision it started with. Turning the automatic refresh on or off is a change to the draft like any other, and reaches live sessions with the next publish.

## AgentKnowledgeBaseConfig Objects
    
    
    class AgentKnowledgeBaseConfig(APIModel)
    

#### knowledge_sources

Read-only: one entry per attached knowledge source, in knowledge_source_ids order, with the name, file name, pinned revision_number, chunk count and size stored in this config. Not accepted on write: to send a GET knowledge_base back in PATCH, drop this field first, or the request is rejected with 422.

## AgentContextConfig Objects
    
    
    class AgentContextConfig(APIModel)
    

Facts the platform tells the agent on its own, one switch per fact. The same mechanism as a guardrail with the opposite sign: a guardrail is a prompt addition that constrains, a context switch is one that informs.

## AgentLLMCustomConfigRedacted Objects
    
    
    class AgentLLMCustomConfigRedacted(APIModel)
    

Read entity: the stored api_key never leaves the collection. The headers read back as stored, like the non-credential headers of a webhook tool.

#### response_timeout_ms

Milliseconds each request waits for your endpoint to start its response. Null: the default, 10000 ms (10 seconds).

## AgentLLMTimeouts Objects
    
    
    class AgentLLMTimeouts(APIModel)
    

How long one model gets per reply (manual only), read model.

## AgentVariablesConfig Objects
    
    
    class AgentVariablesConfig(APIModel)
    

Defaults for `{{name}}` placeholders and what a placeholder without a value does.

## AgentConfig Objects
    
    
    class AgentConfig(APIModel)
    

#### config_hash

Opaque content hash of this configuration as stored. On a draft it is the config_hash the next publish gives the version, so it equals the live version’s config_hash when nothing is unpublished. Pass it to Publish Agent as expected_config_hash.

#### mode

What runs the agent’s voice calls. pipeline, the default, chains the agent’s speech recognition (asr), language model (llm) and speech model (voice.engine). realtime puts Fish Audio’s realtime voice model, realtime-1-mini, on the call. One model listens, takes turns, writes the replies and speaks them in the agent’s voice (voice.voice_id), with the agent’s prompt and tools. Under realtime the agent keeps its llm, asr, voice.engine, voice.tts_model and turn-taking settings. They do not act on a realtime call and run the agent’s text conversations, its tests and the calls the realtime model does not take. It runs sessions in every language. A call it cannot take runs as pipeline with the agent’s text-to-speech model. Knowledge base documents are not used on realtime calls.

## AgentCustomLLMTestResult Objects
    
    
    class AgentCustomLLMTestResult(APIModel)
    

Result of testing a custom LLM endpoint. A problem with your endpoint is reported here, not as an HTTP error: `error` explains it and `type` and `reason` name it.

#### status_code

HTTP status your endpoint returned; null when it was never reached.

#### streams_content

True when your endpoint streamed at least one chunk with text or a tool call.

#### tools_sent

Number of the agent’s tools included in the request, in OpenAI function format.

#### tool_calls_returned

Number of distinct tool calls your endpoint streamed back.

#### ttft_ms

Milliseconds from sending the request to the first chunk with text or a tool call; null when none arrived.

#### latency_ms

Total test time in milliseconds.

#### error

Readable explanation when the test failed; null on success. It is written for people and may change, so branch on `type` and `reason` instead.

#### type

Kind of failure, with the same values as `type` in a session’s `llm_endpoint_errors`: `http_error` (your endpoint answered with a non-2xx status), `timeout`, `connection_error` (no answer) or `invalid_response` (a 2xx reply that was not usable). Null when the test succeeded.

#### reason

Detail for `connection_error` and `invalid_response`, with the same values as `reason` in `llm_endpoint_errors`. For `connection_error`: `dns_failed`, `connection_refused`, `connection_reset`, `tls_failed`, `address_not_allowed` (an address Fish does not call) or `unknown`. For `invalid_response`: `not_event_stream` (the reply was not a stream), `empty_reply` (no text and no tool call) or `unknown` (the stream carried an error). Null otherwise.

## AgentDataRetentionPolicy Objects
    
    
    class AgentDataRetentionPolicy(APIModel)
    

The team policy bounding how long an agent may keep session content.

#### zero_data_retention

Whether the team has Zero Data Retention enabled.

#### default_hours

The team’s default retention in hours when an agent leaves `hours` as null. Null means content is kept indefinitely.

#### min_hours

Shortest retention in hours an agent may choose. 0 deletes session content right after each call.

#### max_hours

Longest retention in hours an agent may choose under the team’s current policy.

## AgentDataRetention Objects
    
    
    class AgentDataRetention(APIModel)
    

An agent’s data retention setting together with the team policy that bounds it.

#### agent_id

The agent ID.

#### hours

The agent’s configured retention in hours. Null follows the team default. 0 deletes session content right after each call.

#### effective_hours

The retention in hours applied to new sessions after enforcing the team policy. Null means content is kept indefinitely.

#### policy

The team policy that determines defaults and allowed bounds.

## AgentDataRetentionUpdateResult Objects
    
    
    class AgentDataRetentionUpdateResult(APIModel)
    

#### agent_id

The agent ID.

#### hours

The agent’s configured retention in hours. Null follows the team default. 0 deletes session content right after each call.

#### effective_hours

The retention in hours applied to new sessions after enforcing the team policy. Null means content is kept indefinitely.

#### policy

The team policy that determines defaults and allowed bounds.

#### rescheduled_sessions

Number of existing unpurged sessions whose retention this change shortened. Their content is deleted once the new period has passed since each call ended.

## AgentDeployment Objects
    
    
    class AgentDeployment(APIModel)
    

One change of the live version.

#### action

`publish`: a published draft became a new version and went live. `rollback`: the live version moved to an existing version.

#### version_number

The version that went live.

#### previous_version_number

The version that was live before; null on the first publish.

#### source

Where the change was made. `unknown` marks changes from before deployments were recorded.

#### reason

The `reason` given on a rollback; null otherwise.

## AgentIntegrationAttachment Objects
    
    
    class AgentIntegrationAttachment(APIModel)
    

#### pre_tool_speech

What the caller hears as one of this attachment’s tools starts, one setting for all of them. `auto` (the default for a new attachment): the platform decides for each call whether a line is worth saying, and the model writes the line when one is said. `off`: nothing (what an attachment made before this field reads as).

## AgentPublishResult Objects
    
    
    class AgentPublishResult(APIModel)
    

#### is_live

Whether this is the version new sessions run. Exactly one version of an agent is live, and after a rollback it is not necessarily the highest version_number.

#### config

The immutable configuration snapshot this version pinned at publish time.

#### created

Whether this call created a new version. False when the draft already matched the live version, which is returned unchanged.

## AgentVersionSummary Objects
    
    
    class AgentVersionSummary(APIModel)
    

#### is_live

Whether this is the version new sessions run. Exactly one version of an agent is live, and after a rollback it is not necessarily the highest version_number.

## AgentRollbackResult Objects
    
    
    class AgentRollbackResult(APIModel)
    

#### version

The version that is live now (`is_live: true`).

#### previous_version_number

The version that was live before the call.

#### changed

Whether the live version moved. False when the target was already live; nothing is written then.

## AgentSessionKeypadMenu Objects
    
    
    class AgentSessionKeypadMenu(APIModel)
    

How the keypad menu of an inbound phone call ended. `outcome` is `selected` when the caller chose an option, `no_input` or `no_match` when no attempt got a valid choice (the last one had no input, or input matching no option), and `skipped` when the menu could not run (a resumed conversation or no SIP caller). `value` is what the menu variable received: the chosen option’s value, or the fallback value when the caller never made a valid choice.

## SessionCampaign Objects
    
    
    class SessionCampaign(APIModel)
    

#### attempt

Which call to this contact this is, from 1.

#### callback

A call to this contact before this one asked to be called back.

## AgentSessionInitWebhookIgnored Objects
    
    
    class AgentSessionInitWebhookIgnored(APIModel)
    

Something the inbound call’s conversation-init webhook answered that the session left out. The call connected without it.

#### path

Where it was in the answer: `overrides.<section>` for an override (a section is left out whole), `dynamic_variables.<name>` for a variable, else the field’s name.

#### reason

invalid: the wrong shape, or refused as a session creation would refuse it. not_supported: a section a session cannot override. conflict: a deprecated field sent beside the section it belongs to. too_large: over its size limit.

#### message

Why, for people to read. Not a stable value.

## AgentSessionSilenceWindow Objects
    
    
    class AgentSessionSilenceWindow(APIModel)
    

One stretch of a session that was billed at the silence rate.

#### started_at

When the discount began, as an RFC 3339 timestamp in UTC: the moment neither side had spoken for 10 seconds, or the start of the billed seconds when the silence was already running.

#### ended_at

When it ended, as an RFC 3339 timestamp in UTC: the moment either side spoke again, or the end of the seconds billed at the agent rate (the end of the session, the agent leaving, or the moment a transfer connected the caller to a person).

## AgentSessionLlmModelRef Objects
    
    
    class AgentSessionLlmModelRef(APIModel)
    

A model as the agent config names it: a platform model id in `model`, or a customer endpoint in `custom` (never its key).

## AgentSessionMessageItem Objects
    
    
    class AgentSessionMessageItem(APIModel)
    

One transcript message; system messages never surface here.

#### created_at

When the message was written to the session record, which is the order of the items. It is not when the message was said. An agent message is written once the agent has finished saying it, and a user message about a second after the user stopped speaking, once the platform has decided that their turn is over. `started_at` and `ended_at` are when the message was said.

#### started_at

When the message started to be said. Agent messages: the moment the platform began to play its first audio (for a reply sent as text, the moment its first text was sent). User messages: the first sound the platform heard in the user’s turn. That can be several seconds before the words of the message, for example when the user said a short “okay” first, or “hello” as they picked up, which is not part of the message’s text. Do not use it to measure how long the user spoke. On a session whose `voice.engine` is `live3`, an agent message starts where the user began to hear the agent answer after they stopped speaking: a short word of the voice’s own (“Okay,”) counts, even with a pause before the message’s text, so it can be up to 2 seconds before that text. Null on a user message that was typed or entered on the keypad, on a line the agent did not say through its voice or its reply stream, on the messages of a `live3` session that the fallback voice said or that were sent as text, and on sessions recorded before the field existed.

#### ended_at

When the message stopped being said. Agent messages: the end of its audio, which includes the short silence the voice leaves at the end (about half a second, up to a second after a very long reply), or the moment its sound stopped when the message was interrupted. On a session whose `voice.engine` is `live3` it is the end of the agent’s last sound, which fades out, so 0.1 to 0.5 seconds of it can be too faint to hear. User messages: the user’s last sound before the platform decided that their turn was over. How long a user waited for the agent is the agent message’s `started_at` minus the `ended_at` of the user message before it. Null in the same cases as `started_at`, and either of the two can be null on its own.

#### interrupted

True when this assistant reply was cut off before it finished; `content` is then roughly the part that was spoken and may run a few words past the point where playback stopped. Null on complete replies, on user messages and on messages from before the field existed (it is never false).

#### interrupted_by

What cut the reply off, set together with `interrupted`: `user_speech` (the caller talked over it), `user_message` (the user typed a message), `keypad` (a key press), `client` (your client sent an interrupt), `session_end` (the session ended mid-reply, for example the caller hung up). New values may be added, so treat unknown values as an unspecified cause. Null when `interrupted` is null, and on older cut-off replies that did not record a cause.

## AgentSessionToolCallItem Objects
    
    
    class AgentSessionToolCallItem(APIModel)
    

Tool invocation, mirroring the realtime `tool.started` event; `call_id` matches the SDK event’s callId, so live UIs and history line up.

#### transfer_id

Set when the agent made this tool call on a warm transfer’s consult call, the call to the transfer destination while the caller is on hold. It is the `call_id` of that transfer item. Null for a tool call made in the conversation with the caller.

## AgentSessionTransferMessage Objects
    
    
    class AgentSessionTransferMessage(APIModel)
    

One line of a warm transfer’s private consult call: `assistant` is the agent briefing, `transfer_target` the person it dialed.

#### created_at

When the line was written to the session record. An `assistant` line is written once the agent has finished saying it, so this is after the end of its speech: `started_at` is when the agent started to speak.

#### started_at

`assistant` lines: when the agent started to say it on the consult call, the moment the platform began to play its first audio. Measure the wait between the transfer’s `answered_at` and the agent’s briefing to this time, not to `created_at`. Null on `transfer_target` lines and on sessions recorded before the field existed.

#### ended_at

`assistant` lines: when the agent stopped saying it, the end of its audio, which includes the short silence the voice leaves at the end (about half a second), or the moment its sound stopped when it was interrupted. Null in the same cases as `started_at`.

## AgentSessionTransferItem Objects
    
    
    class AgentSessionTransferItem(APIModel)
    

One transfer attempt. `call_id` matches its `_transfer_call` tool_call item. A warm transfer’s consult call (the caller on hold meanwhile) is in `messages`, never in the caller’s message items. `merged` and `referred` succeeded, and `outcome` is null while the attempt runs.

#### sip_status

dial_failed and refer_failed: the final SIP response code the carrier gave. Null when it gave none.

#### sip_reason

dial_failed and refer_failed: the reason text the carrier or SIP server sent with sip_status, verbatim, for example `Proxy Authentication Required`. Null when it sent none.

#### dial_status

dial_failed and refer_failed: why the transfer target could not be reached, classified from sip_status the same way as an outbound call’s dial_status.

#### decline_reason

declined: the agent’s summary of why the transfer target declined. Null when none was given. What they actually said is in messages.

#### consult_end_reason

consult_closed: how the consult call ended before the caller was connected. Null when it cannot be told.

#### transferred_call_ended_at

merged and referred: when the call between the caller and the transfer target ended. Null while it is still on. A cold transfer waits for the carrier’s call record (up to about an hour) and stays null on imported SIP numbers.

#### transferred_call_duration_seconds

merged and referred: how long the caller talked with the transfer target. Warm: from ended_at to transferred_call_ended_at. Cold: the carrier’s call record, 0 when the target never really answered.

#### transferred_call_end_reason

merged: how the call between the caller and the transfer target ended. caller_hangup: the caller hung up (on an outbound call, the person the agent called). transfer_target_hangup: the transfer target hung up. conversation_timeout: the call reached the agent’s maximum call duration, counted from the start of the call. connection_lost: a line dropped, nobody hung up. Null when it cannot be told, and always null on a cold transfer.

## AgentSessionToolErrorDetail Objects
    
    
    class AgentSessionToolErrorDetail(APIModel)
    

A failed tool call’s structured reason, beside the `error` string. Only `_transfer_call` fills it so far: `status_code` is then why the transfer did not connect (not_placed, busy, no_answer, declined, voicemail, ivr, hung_up, merge_failed or caller_hangup, the last when the caller hung up during the transfer). The gateway’s keys, forwarded as they are.

## AgentSessionToolResultItem Objects
    
    
    class AgentSessionToolResultItem(APIModel)
    

Tool outcome (`tool.completed`/`tool.failed` twin). A call that never resolved (session died mid-flight) has no result item.

#### transfer_id

Set when the agent made this tool call on a warm transfer’s consult call, the call to the transfer destination while the caller is on hold. It is the `call_id` of that transfer item. Null for a tool call made in the conversation with the caller.

## AgentSessionAnalysisResult Objects
    
    
    class AgentSessionAnalysisResult(APIModel)
    

The post-call analysis of the session.

#### error

error: why the analysis failed. Null for every other status.

#### transcript_incomplete

True when the transcript still looked cut short after the analysis waited for it, so the summary, data and criteria may rest on an incomplete conversation. Can be true for completed and skipped.

#### output_limit_reached

True when the analysis output reached its length limit before writing every configured item. Completed entries are kept, and unreached data fields or criteria return null or unknown.

#### finished_at

When the analysis finished, as an RFC 3339 timestamp in UTC, for example `2026-07-20T06:05:07.250000Z`. Null while it has not finished.

## AgentSessionLlmEndpointError Objects
    
    
    class AgentSessionLlmEndpointError(APIModel)
    

One failed reply from the customer’s own LLM endpoint, after the platform’s single retry within the request, or one reply the model’s provider refused (a platform model’s included).

  * http_error: the endpoint answered with a non-2xx status.
  * timeout: no response within the request timeout.
  * connection_error: the request got no answer. `reason` is dns_failed, connection_refused, connection_reset, tls_failed, address_not_allowed (an address the platform does not call) or unknown.
  * invalid_response: a 2xx response that was not a usable reply. `reason` is not_event_stream (a streamed request answered with something else), stream_incomplete (the stream ended without a finish_reason, usage or output), empty_reply (no text and no tool call), refused (the model’s provider finished the reply as a refusal, a content filter or a policy block: `response_body` is what it said) or unknown.



## AgentSessionLlmFallback Objects
    
    
    class AgentSessionLlmFallback(APIModel)
    

One move of a reply to another model.

  * error: the model failed the request.
  * timeout: no reply within the platform’s own time limit (outside manual; in manual every model has a first-token limit, 5 seconds when not set).
  * ttft_timeout: no first token within the model’s `ttft_timeout_ms`.
  * total_timeout: the reply, nothing of it spoken yet, not finished within the model’s `total_timeout_ms`.
  * empty: the model’s response stream broke off with no output and no end signal (a provider failure). A reply the model finished with nothing in it is the agent staying silent, not a fallback.
  * refused: the model’s provider finished the reply as a refusal with no output (a content filter or a policy block), and the next model was asked instead.
  * kick_in: running in parallel, the first fallback’s reply was used because the agent’s own model had no first token within `kick_in_ms`.



## AgentSessionEngineRef Objects
    
    
    class AgentSessionEngineRef(APIModel)
    

What a session speaks with, in the terms of the agent’s `voice` settings. The engine of an agent in `mode` realtime reads realtime.

## AgentSessionEngineFallback Objects
    
    
    class AgentSessionEngineFallback(APIModel)
    

One time the session did not speak with the speech engine or the voice its agent is set up with. `from` is what it was set up with, `to` is what spoke instead.

  * unsupported_language: the speech engine does not speak the session’s language in the agent’s voice, so the whole session was spoken by the agent’s text-to-speech model. live3 speaks English, and in a Voice Library voice or a clone also Japanese, Chinese, Korean, Spanish, French, German and Portuguese. Its own voices speak English only. `detail` is the session’s language.
  * invalid_config: the speech engine refused the agent’s voice settings, so the whole session was spoken by the agent’s text-to-speech model. `message` is what the engine said. A voice the engine cannot use is one of them, and `detail` then names the cause (for example no_clip, too_short or not_found).
  * engine_unavailable: the speech engine was not available, when the session started or from `occurred_at` during it. Replies from `occurred_at` on were spoken by the agent’s text-to-speech model, which is the whole session when the engine could not take it. A realtime session the engine could not take ran from its start on the agent’s own llm, asr and text-to-speech model.
  * voice_unusable: on older sessions only. The speech engine could not use the agent’s voice, so the session stayed on the engine and spoke in the voice `to` names. When the cause is the voice itself, `detail` names it (for example no_transcript, too_long, text_mismatch, no_clip or not_found) and `message` is what the engine said. Such a session is now spoken by the agent’s text-to-speech model and reported as invalid_config.



## AgentSessionEngineRefusal Objects
    
    
    class AgentSessionEngineRefusal(APIModel)
    

Why the session ended without running: the agent’s `voice.engine` is live3 with `voice.live3_fallback` set to none, and live3 could not run the session. No text-to-speech model spoke in its place, so the session ended with conversation_status error and end_reason internal_error. `from` is what the session was set up to speak with. The fields read as an `engine_fallbacks` item’s.

  * unsupported_language: live3 does not speak the session’s language, or the session is in another language than English and uses one of live3’s own voices. `detail` is the session’s language.
  * invalid_config: live3 refused the agent’s voice. `detail` names the cause (for example no_clip, silent, too_short or not_found) and `message` is what the engine said.
  * engine_unavailable: live3 does not offer the agent’s own voices to its workspace.



## AgentSessionLatencySummary Objects
    
    
    class AgentSessionLatencySummary(APIModel)
    

First-response latency of one turn, in whole milliseconds; null when it could not be measured.

#### eou_ms

Delay of the end-of-utterance decision.

#### llm_ms

LLM time to first token.

#### tts_ms

Speech synthesis time to first audio byte.

#### voice_to_voice_ms

From the caller finishing speaking to the first agent audio.

## AgentSessionTurn Objects
    
    
    class AgentSessionTurn(APIModel)
    

What the platform measured for one conversation turn. The turn’s messages are in `items`, matched by `turn_id`.

## AgentSession Objects
    
    
    class AgentSession(APIModel)
    

#### conversation_status

How the conversation went, derived from `status` and `end_reason`. Current values: `active` is still going; `resolved` ended normally, which does not mean the caller’s problem was solved; `escalated` was transferred to a person; `missed` is a call nobody connected to, or one the caller left before the agent started; `error` is a conversation the platform ended because something failed; `deleted` is a session your team deleted (see `deleted_at`). New values may be added, so treat an unknown value as a status you do not recognise rather than an error. Filter the list with `conversation_status`, which accepts every value above but `deleted`.

#### rejection_reason

Why an inbound phone call was refused before entering a session (when end_reason is call_rejected). Null on all other sessions.

#### rejection_detail

Human-readable detail for rejection_reason when extra context is available, such as missing dynamic variable names or phone number status. Null when no extra context applies. Intended for display, wording is not guaranteed to stay stable.

#### dial_sip_status

busy, no_answer and failed: the final SIP response code the carrier or your SIP trunk gave to the outbound dial. Null on an answered call and when it gave none.

#### dial_sip_reason

The reason text the carrier or your SIP trunk sent with dial_sip_status, verbatim, for example `Busy here`. Null when it sent none.

#### answered_by

Who picked up an answered outbound call. `voicemail` when a voicemail was recognized during the call or read from the transcript after it. `human` when a person reacted to the agent in words. `unknown` until the call was read after it ended, and when nothing reacted to the agent: silence, a phone menu, call screening, a pickup followed by a hangup. The final value is the one in `call.analyzed`, or in a later read when `do_not_call_requested` is null there.

#### do_not_call_requested

Answered outbound calls: whether the person asked not to be called again, read from the transcript after the call ended. Null until then, when the call could not be read, and on other sessions.

#### callback_requested

Answered outbound calls: whether the other side asked for the call to be made again at another time, read from the transcript after the call ended. Null until then, when the call could not be read, and on other sessions.

#### callback_at

When to call again, UTC, worked out from what was said and the callee’s local time when the call ended. Null when no time was said and when `callback_requested` is not true.

#### callback_time_stated

Whether `callback_at` is a clock time or a delay that the person the call was for said themselves. False for a part of the day, a day with no time, a time someone else gave and a time the agent proposed.

#### silence_duration_seconds

Seconds of the session that were billed at the silence rate: of every stretch in which neither side spoke, the part past its first 10 seconds. They are part of the billed agent seconds. Null when none were: the session had no such silence, is not billed yet, or is priced by an Enterprise contract, which bills silence as the contract says.

#### silence_saved_amount

What the silence rate took off the session’s bill, in USD as a decimal string with six decimals, for example `0.066500`: the price of silence_duration_seconds at the session’s own agent minute, less what they were billed. Null whenever silence_duration_seconds is null.

#### deleted_at

When your team deleted the session, as an RFC 3339 timestamp in UTC. Null on a session that was not deleted. A deleted session stays in the list and in `total`. Its `conversation_status` is `deleted` and it keeps `session_id`, `agent_id`, `agent_name`, `status`, `source`, `direction`, `created_at` and `campaign`. Every other field is null or empty, and its detail has no items, analysis or recording.

#### campaign

The outbound campaign that placed this call and the contact it called. Null on every other session.

#### overrides

The overrides the session ran with, in the shape of `PATCH /v1/agent/agents/{agent_id}/config`: only what was overridden. Deprecated flat fields come back at their new paths. Credentials (`api_key`, `auth_password`, the custom LLM’s `headers`) are never returned. `{}` when nothing was overridden, null once the session’s content is deleted under its data retention.

#### init_webhook_ignored

What the agent’s conversation-init webhook answered that this inbound call left out, in order. Null when no webhook was asked, and once the session’s content is deleted under its data retention.

#### silence_windows

The stretches of the session that were billed at the silence rate, oldest first, never overlapping. Each lies inside the seconds billed at the agent rate. Their time adds up to silence_duration_seconds in whole seconds, except for a silence whose position was not recorded, which has no window. Empty when silence_duration_seconds is null.

#### engine_refusal

Why the session ended without running. Set only when the agent’s `voice.engine` is live3, its `voice.live3_fallback` is none and live3 could not run the session, which then ended with conversation_status error and end_reason internal_error. Null for every other session. Same fields as an `engine_fallbacks` item without `to`, since nothing spoke instead.

#### turns

Per-turn latency, ascending by `turn_id`. Only returned when `include=turns` is set; null otherwise. A turn’s messages and tool calls are in `items` with the same `turn_id`.

## AgentSessionDeleteOutcome Objects
    
    
    class AgentSessionDeleteOutcome(APIModel)
    

#### outcome

What happened to this session. `deleted`: the session is deleted, by this request or an earlier one. `not_found`: your team has no session with this ID. `in_progress`: the call, or the work that follows it, is still running, so the session was not deleted. Send the request again shortly. `failed`: the session could not be deleted this time and was left unchanged. Treat a value you do not know as not deleted.

## AgentSessionDeleteResult Objects
    
    
    class AgentSessionDeleteResult(APIModel)
    

#### results

One result per requested session ID, in the order the IDs were first listed.

## AgentSessionListenToken Objects
    
    
    class AgentSessionListenToken(APIModel)
    

Read-only live monitor credentials for an active session.

## AgentSessionTransferRecording Objects
    
    
    class AgentSessionTransferRecording(APIModel)
    

A warm transfer’s consult call, recorded apart from the caller, who was on hold meanwhile. `transfer_id` is the transfer item’s `call_id`.

## AgentSessionSummary Objects
    
    
    class AgentSessionSummary(APIModel)
    

One list row: lifecycle facts only — the conversation timeline lives on the detail endpoint (Retell-style thin list).

#### conversation_status

How the conversation went, derived from `status` and `end_reason`. Current values: `active` is still going; `resolved` ended normally, which does not mean the caller’s problem was solved; `escalated` was transferred to a person; `missed` is a call nobody connected to, or one the caller left before the agent started; `error` is a conversation the platform ended because something failed; `deleted` is a session your team deleted (see `deleted_at`). New values may be added, so treat an unknown value as a status you do not recognise rather than an error. Filter the list with `conversation_status`, which accepts every value above but `deleted`.

#### rejection_reason

Why an inbound phone call was refused before entering a session (when end_reason is call_rejected). Null on all other sessions.

#### rejection_detail

Human-readable detail for rejection_reason when extra context is available, such as missing dynamic variable names or phone number status. Null when no extra context applies. Intended for display, wording is not guaranteed to stay stable.

#### dial_sip_status

busy, no_answer and failed: the final SIP response code the carrier or your SIP trunk gave to the outbound dial. Null on an answered call and when it gave none.

#### dial_sip_reason

The reason text the carrier or your SIP trunk sent with dial_sip_status, verbatim, for example `Busy here`. Null when it sent none.

#### answered_by

Who picked up an answered outbound call. `voicemail` when a voicemail was recognized during the call or read from the transcript after it. `human` when a person reacted to the agent in words. `unknown` until the call was read after it ended, and when nothing reacted to the agent: silence, a phone menu, call screening, a pickup followed by a hangup. The final value is the one in `call.analyzed`, or in a later read when `do_not_call_requested` is null there.

#### do_not_call_requested

Answered outbound calls: whether the person asked not to be called again, read from the transcript after the call ended. Null until then, when the call could not be read, and on other sessions.

#### callback_requested

Answered outbound calls: whether the other side asked for the call to be made again at another time, read from the transcript after the call ended. Null until then, when the call could not be read, and on other sessions.

#### callback_at

When to call again, UTC, worked out from what was said and the callee’s local time when the call ended. Null when no time was said and when `callback_requested` is not true.

#### callback_time_stated

Whether `callback_at` is a clock time or a delay that the person the call was for said themselves. False for a part of the day, a day with no time, a time someone else gave and a time the agent proposed.

#### silence_duration_seconds

Seconds of the session that were billed at the silence rate: of every stretch in which neither side spoke, the part past its first 10 seconds. They are part of the billed agent seconds. Null when none were: the session had no such silence, is not billed yet, or is priced by an Enterprise contract, which bills silence as the contract says.

#### silence_saved_amount

What the silence rate took off the session’s bill, in USD as a decimal string with six decimals, for example `0.066500`: the price of silence_duration_seconds at the session’s own agent minute, less what they were billed. Null whenever silence_duration_seconds is null.

#### deleted_at

When your team deleted the session, as an RFC 3339 timestamp in UTC. Null on a session that was not deleted. A deleted session stays in the list and in `total`. Its `conversation_status` is `deleted` and it keeps `session_id`, `agent_id`, `agent_name`, `status`, `source`, `direction`, `created_at` and `campaign`. Every other field is null or empty, and its detail has no items, analysis or recording.

#### campaign

The outbound campaign that placed this call and the contact it called. Null on every other session.

## AgentSessionToken Objects
    
    
    class AgentSessionToken(APIModel)
    

A created session and what a client needs to join it.

## AgentTemplateLocaleText Objects
    
    
    class AgentTemplateLocaleText(APIModel)
    

Gallery and setup-form text in one UI locale, already localized.

## AgentTemplateField Objects
    
    
    class AgentTemplateField(APIModel)
    

#### key

The key of the field, as `fields` in a create names it.

## AgentDisclosurePatch Objects
    
    
    class AgentDisclosurePatch(APIModel)
    

#### mode

`off` (default): no notice. `text`: the agent says `text`. `audio`: the clip named by `audio_asset_id` is played.

#### text

With `mode` `text`, the words the agent says. With `mode` `audio`, what the clip says, which is what the transcript shows. Takes `{{variables}}` like `first_message`. Required when `mode` is `text` or `audio`. Up to 2,000 characters.

#### voice_id

`text` mode: the voice the notice is said in. A Voice Library voice or one of your clones by id, or one of the live3 speech model’s own voices by its lowercase name (clara, nora, owen, marco, milo, jonah, harper, patricia, maddie, ethan, tyler, brianna), whatever `voice.engine` is: the notice is then said in that voice’s Voice Library counterpart. `null` (default): the agent’s voice. An id your workspace cannot use is rejected with 422, as `voice.voice_id` is, when the notice starts to use it.

#### speed

`text` mode: speaking rate of the notice, 0.5 to 2.0. It takes the place of `voice.speed` for the notice, it does not multiply it. `null` (default): `voice.speed`.

#### audio_asset_id

`audio` mode: the id of a clip uploaded through `POST /v1/agent/disclosure-clips`. Required when `mode` is `audio`. If the clip is deleted, the agent says no notice until another clip is set.

## AgentPromptPatch Objects
    
    
    class AgentPromptPatch(APIModel)
    

#### system_prompt

Limited to 64000 tokens (o200k_base), fewer on a model that lists a smaller `max_system_prompt_tokens` (`GET /v1/agent/llm-models`), 32000 on `realtime-1-mini` when `mode` is `realtime`; keeping it under 2000 tokens is recommended for latency and cost.

#### first_message_start

When the opener plays. `agent_first` (default): the agent speaks as soon as the call connects. `wait_for_caller`: the agent waits for the caller to speak first and plays the opener anyway once `first_message_max_wait_ms` has passed. `wait_for_caller` needs a `fixed` or `prompt` opener: with `first_message_mode` `off` the write is rejected with 422, and the stored values stay as they were. With a `fixed` opener the agent speaks after the caller does, or when the wait runs out; with a `prompt` opener it answers what the caller said first.

#### first_message_max_wait_ms

Milliseconds (1000-5000, default 3000) a `wait_for_caller` agent waits before it speaks anyway. Stored but has no effect while `first_message_start` is `agent_first`.

#### first_message_interruptible

Whether the caller can cut the opener off. `true`: interruptible. `false`: protected, the opener always plays to the end and what the caller says meanwhile is dropped, not answered afterwards. `null` or omitted (default): interruptible, the same as `true`. It does not follow `conversation.interruptible`. Reads always return `true` or `false`.

#### disclosure

A notice the agent says before its opening line on voice conversations, for example that the call is recorded or that the caller is talking to an AI. It is said word for word and cannot be interrupted: what the caller says over it is dropped and not answered afterwards. With `first_message_start` `wait_for_caller` it is said right before the opening line, once the wait is over. Text conversations do not send it. Patched field by field: a field left out keeps its value, and every field stays stored when `mode` changes.

## AgentBackgroundSoundPayload Objects
    
    
    class AgentBackgroundSoundPayload(APIModel)
    

Write shape: replaces voice.background_sound as a whole (AgentVoicePatch null resets to the default). Strict, unlike the read model: a bad pairing 422s instead of silently falling back.

## AgentVoicePatch Objects
    
    
    class AgentVoicePatch(APIModel)
    

#### voice_id

The agent’s voice: a Voice Library voice or one of your clones by id, or with engine live3 one of the speech model’s own voices by its lowercase name (clara, nora, owen, marco, milo, jonah, harper, patricia, and for the DT situation maddie, ethan, tyler, brianna). A name is rejected while the engine is fish_tts. When a session of an agent on one of the names runs on Fish TTS (a language other than English, or the speech model unavailable), it speaks a Voice Library counterpart of that voice. An id your workspace cannot use is rejected with 422 when it is set: one that is not in the Voice Library, is private to another workspace, was taken down, or is not a trained text-to-speech voice.

#### engine

Speech engine. live3 (the default for new agents) puts the Fish full-duplex speech model on the call: it listens while it speaks and takes turns on its own. It speaks English, and in a Voice Library voice or a clone also Japanese, Chinese, Korean, Spanish, French, German and Portuguese (ja, zh, ko, es, fr, de, pt). The speech model’s own voices are English: an agent on one of them runs sessions in another language on fish_tts, and so does every agent for a session in a language outside these eight. fish_tts speaks the model’s text through Fish TTS in the agent’s voice, and is what agents from before the engine existed run. While the engine is live3, speech recognition is managed automatically by the platform, and switching to live3 turns asr.multilingual on unless the same patch sets it. An agent still on the default voice also starts on the speech model’s voice Clara at the switch, unless it had one of the speech model’s voices before or the same patch picks a voice. An agent with a voice of its own keeps speaking it.

#### live3_prompt

live3 only. The situation the speech model speaks in: P2 (phone support), DT (drive-thru) or AIR (airline). Empty: the default. Ignored on fish_tts.

#### live3_fallback

live3 only. What happens to a session live3 cannot speak. fish_tts (default): the session runs on Fish TTS in the agent’s voice, and the session lists why in engine_fallbacks. none: no Fish TTS. What can be known before the call is refused with 422: publishing, making an older version live, or creating a session (web or outbound call, the console test call too), when the language is not one live3 speaks (en, ja, zh, ko, es, fr, de, pt), when one of the speech model’s own voices meets a language other than English, or when the agent’s voice is not a Voice Library voice or clone the team can use. A session’s overrides are checked the same way, once laid over the config. Draft saves are not checked. An inbound call’s conversation-init webhook voice override that live3 cannot run is left out, and the call runs on the agent’s own voice and language. A session live3 still cannot run (an inbound call, or a voice the engine refuses when the call starts) ends with conversation_status error and end_reason internal_error, and the session’s engine_refusal says why. Ignored on fish_tts.

#### effect

How the agent’s voice sounds on web calls (the console test call, the widget, the SDK). none (default): the clean voice. phone: a handset line, the 300 to 3400 Hz band with the codec’s grain. intercom: a small overdriven speaker, as at a drive-thru order post or a door intercom. Phone and WhatsApp calls already sound like a line and ignore it.

#### background_sound

A looping ambience the worker mixes under the agent’s voice. volume is the ambience’s gain relative to the agent’s voice, 0–1 (default 0.15). custom_asset_id names an uploaded clip (POST /agent/background-sounds) and is required with preset “custom”, refused otherwise. Replaces the whole object; null resets to off.

## AgentAsrPatch Objects
    
    
    class AgentAsrPatch(APIModel)
    

#### strict_language

Enforces voice.speaking_language whatever multilingual says: speech recognized as another language reaches the agent as [unintelligible speech]. Language is detected per utterance, so a short or heavily accented phrase in the speaking language can occasionally be detected as another language and replaced too. With deepgram:nova-3, speech in another language is usually not transcribed at all. Only enable it when you explicitly need to stop the agent from understanding other languages.

## AgentBackchannelPatch Objects
    
    
    class AgentBackchannelPatch(APIModel)
    

#### enabled

Whether the agent backchannels. Default true. false turns them off: the agent may still add one now and then, and the first sound after the caller stops can come a little later.

#### strength

How readily the agent backchannels, a whole number from 1 (rarely) to 10 (at nearly every pause). null (default): the speech engine’s own setting, 6 on live3. Send null to go back to it. Not used while enabled is false.

## AgentReengageStepPatch Objects
    
    
    class AgentReengageStepPatch(APIModel)
    

#### after_seconds

Seconds of silence, counted from the end of what the agent last said, before this follow-up, 3 to 600 seconds.

#### message

Text the agent says word for word as this follow-up, at most 500 characters. `{{variable}}` placeholders are filled in for each session. "" (default) lets the agent word the follow-up itself.

## AgentReengageSchedulePatch Objects
    
    
    class AgentReengageSchedulePatch(APIModel)
    

Evenly spaced follow-ups, expanded into reengage.steps on write.

#### first_seconds

Seconds of silence, counted from the end of what the agent last said, before the first follow-up, 3 to 600 seconds.

#### interval_seconds

Seconds of silence after one follow-up before the next, 3 to 600 seconds.

#### count

How many follow-ups, 1 to 10.

#### messages

Texts the agent says word for word, one per follow-up in order, at most `count` items, each with the limits of a step’s message. With fewer items than `count` the last one repeats. Omit it and the agent words every follow-up itself.

## AgentReengagePatch Objects
    
    
    class AgentReengagePatch(APIModel)
    

#### enabled

Whether the agent follows up when the caller stays silent (default false). `steps` sets when and what it says. Turning this off keeps the steps.

#### steps

The follow-ups the agent makes while the caller stays silent, in order, 1 to 10 steps. Used only while `enabled` is true. A new agent starts with two steps, after 8 and 10 seconds. When the caller speaks, the sequence starts over from the first step. Agents created before these settings existed keep their earlier behavior until changed: follow-ups after 5 and 10 seconds, then a hangup 10 seconds later. Replaces the whole list. Cannot be sent together with `schedule`.

#### exhausted_action

What happens when the last follow-up goes unanswered. `wait` (what a new agent starts with): the agent stays quiet until hangup_after_seconds ends the call. `hangup`: the agent hangs up after `exhausted_after_seconds` more seconds of silence. hangup_farewell_mode applies to either hangup. Agents created before this setting existed are on `hangup` until changed.

#### exhausted_after_seconds

Seconds of silence after the last follow-up before the agent hangs up, 3 to 600 seconds (default 10). Used only when `exhausted_action` is `hangup`.

#### schedule

Shorthand for evenly spaced follow-ups, accepted on writes only and never returned. It replaces `steps` with `count` steps (the first after `first_seconds`, each later one after `interval_seconds`) and sets `exhausted_after_seconds` to `interval_seconds` unless the same request sets it. `exhausted_action` stays as it is. Cannot be sent together with `steps`.

## AgentTransferPressKeysPatch Objects
    
    
    class AgentTransferPressKeysPatch(APIModel)
    

#### enabled

When true, on the call to this destination the agent can press phone keys to get through the menu (`_press_keys`), and stay silent while the menu or a hold message plays (`_skip_turn`), before it briefs the person who answers. It works the same whether the caller’s own call is inbound or outbound, and does not depend on `tools.system_tools.press_keys`.

#### instructions

How to get through this number’s phone menu, written for the agent, such as `Press 2 for billing, then enter extension 204.` Optional, at most 500 characters. `{{variable}}` placeholders are filled in for each session. Without it the agent picks keys from the destination’s label and description and from what the caller asked for. Used only while enabled is true, and kept when it is false.

## AgentTransferDestinationPatch Objects
    
    
    class AgentTransferDestinationPatch(APIModel)
    

#### phone_number

Destination in E.164, for type `phone`. Calls through a number bought on the platform can only be transferred to the supported countries. A number in another country is dialed by your own carrier, so it needs an imported SIP number: any imported number for a cold transfer, one with termination configured for a warm transfer. Without such a number in the team the write is rejected. On a call through any other number the destination is left out, and the agent cannot transfer to it.

#### sip_uri

Destination for type `sip`: the SIP address to transfer the call to, written `sip:user@host[:port][;transport=udp|tcp|tls]`, for example `sip:support@pbx.example.com`. The host must be a public domain name or IP address, and a `sips:` URI uses TLS. The URI holds only the address, in at most 512 characters: a password, headers or any other parameter is rejected, so use `auth_username` and `auth_password` for credentials and `headers` for SIP headers. Dynamic variables are not supported in the URI.

#### post_dial_digits

Keys pressed once the destination answers, to reach an extension behind a main number or to get through a fixed phone menu, such as `204` or `ww1w204#`. Optional, for `phone` and `sip` destinations. Allowed: `0-9`, `*`, `#`, `w` (a half-second pause) and `W` (a one-second pause), at most 32 of them. A custom dynamic variable such as `{{extension}}` is filled in for each session; system variables are not supported. The value as written, variables included, is at most 100 characters and holds at most 4 variables, each occurrence of a repeated variable counted. When a session has no usable value for it (missing, empty, or not keys once filled in), a transfer to this destination is refused on that session and the agent tells the caller; with `variables.on_missing` set to `reject`, a missing value refuses the session like any other variable. Pressed on warm transfers only: a cold transfer saves it but presses nothing. With `warm_human_detection` on, and always for `direct`, the transfer counts as answered only once a person speaks after the keys: see `warm_human_detection`. Do not put sensitive values in it, because it travels with the call setup. Empty or absent means no keys.

#### headers

SIP destinations only: custom SIP headers sent with the transferred call, as an object of header names and values, up to 20. A name starts with `X-` followed by letters, digits and hyphens, at most 64 characters in all, or is `User-to-User`. Names are not case-sensitive and `X-Fish-` names are reserved for headers the platform adds itself. A value is 1 to 1024 printable ASCII characters (128 for `User-to-User`) and can contain dynamic variables such as `{{customer_id}}`, filled in when the session starts. When a value cannot be filled in for a call, for example because a variable has no value and no default, the destination is left out of that call. A warm transfer sends the headers on the call the agent places to the destination. A cold transfer hands them to the caller’s carrier, which decides whether to pass them on.

#### warm_briefing_type

How `warm_briefing_instructions` is used. Applies to warm transfers whose warm_connect is `confirm` or `briefing`, and is ignored for cold transfers and `direct`. `prompt` (the default): the instructions guide the agent, which words the briefing itself and adds what it knows about the call. `fixed`: the instructions, with `{{variable}}` placeholders filled in, are exactly what the agent says to the person who answers, with nothing added. With `briefing`, the caller is connected once it is said. With `confirm`, the agent then waits for the person’s answer and can still tell them more about the call if they ask. When `warm_briefing_instructions` is empty, or only whitespace once placeholders are filled in, `fixed` works like `prompt`. With `warm_press_keys` on and `warm_human_detection` off, the agent first gets through the phone menu and says the instructions once a person answers.

#### warm_human_detection

Applies to warm transfers whose warm_connect is `confirm` or `briefing`, and is ignored for cold transfers and `direct`. When true, once the destination answers, the agent stays silent until the other side speaks, then classifies the pickup. A person is briefed as usual. Voicemail or an IVR (phone menu) ends the transfer as failed. A hold queue or silence keeps the agent waiting until `warm_confirm_timeout_seconds` ends the attempt as unreachable. With `post_dial_digits` set, the main number answers first, so the transfer counts as answered only once a person speaks after the keys: hold messages and ringing before that keep the agent silent and waiting. `warm_ring_timeout_seconds`, counted from the dial, bounds that wait and ends it as no answer; `warm_confirm_timeout_seconds` starts when the person speaks. A `direct` destination with `post_dial_digits` always waits this way, then joins the caller once the person has spoken and paused for 1.5 seconds without saying more. If the person keeps talking, the caller is joined about 3 seconds after the person is first heard, once what they said so far has been checked (up to about 3 seconds more). Voicemail or an IVR recognized while it waits fails the transfer instead. A failed transfer follows `on_failure`. Leave it off for destinations whose people are only reachable through a phone menu, because the menu stops the transfer.

#### warm_press_keys

Beta. Key presses on the call in which the agent reaches this destination, for a number that an automated phone menu answers before a person does. Applies to warm transfers whose warm_connect is `confirm` or `briefing`, and is ignored for cold transfers and `direct`. It has no effect while warm_human_detection is true, because that setting ends the transfer when a phone menu answers. With warm_briefing_type `fixed`, the agent gets through the menu first and says `warm_briefing_instructions` word for word once a person answers, unless that text is empty or only whitespace once placeholders are filled in, in which case it words the briefing itself as with `prompt`. The time spent in the menu counts toward `warm_confirm_timeout_seconds`, so such a destination usually needs a longer one. Absent means off. The list of destinations is replaced as a whole, so a destination sent without the field has it off.

#### warm_consult_uses_agent_settings

Compatibility option for warm transfers whose warm_connect is `confirm` or `briefing`, ignored for cold transfers and `direct`. Absent or true (recommended): on the call in which the agent briefs the destination, the agent uses the same turn-taking (response timing: `eagerness`, `response_wait_ms` and `response_max_wait_ms`), interruption (`interruption_sensitivity` and `interruption_ignore_phrases`) and language (`voice.speaking_language`) settings as on the call with the caller. False: that call keeps the older fixed behavior. Destinations that existed before this setting were set to false so their behavior did not change. Either way the destination can interrupt the agent on that call, whatever `interruptible` is set to, except while the agent says `warm_briefing_instructions` word for word under warm_briefing_type `fixed`; talking over that line does not stop it. A destination sent without the field keeps the value of the existing destination it replaces (same label, else a renamed one with the same phone number or SIP URI) and is true when it is new. Send true to switch a destination to the agent’s settings.

#### warm_connected_tone

Warm transfers only (all three `warm_connect` options), ignored for cold transfers. When true, the caller and the person at the destination both hear a built-in tone of about one second the moment the destination is connected into the caller’s call. Independent of `warm_connected_announcement_mode`: both can be on, and then the tone plays first and the announcement follows. Default false: no tone. Kept when the transfer is switched to cold, and has no effect there.

#### warm_connected_announcement_mode

Warm transfers only (all three `warm_connect` options), ignored for cold transfers. A line the agent says, in its own voice, to the caller and the person at the destination right after they are connected, played once and not interruptible, after which the agent leaves. Independent of `warm_connected_tone`: when both are on, the tone plays first and this line follows. `off` (default): no line. `generated`: the agent writes one short line in the caller’s language telling both sides who they are connected with and why, starting when the transfer starts; `warm_connected_announcement_instructions` can replace what the line says. `fixed`: the agent says `warm_connected_announcement_message` word for word. The line plays only once its voice is ready, and nothing replaces it: when they connect it is checked once, and with `warm_connected_tone` on it is checked again when the tone ends, so a line that becomes ready during the tone still follows it. Not ready by then (not yet written, or its voice failed): only the tone plays if `warm_connected_tone` is on, otherwise nothing plays. A value outside these three is rejected. Kept when the transfer is switched to cold, and has no effect there.

#### warm_connected_announcement_instructions

Used when `warm_connected_announcement_mode` is `generated`: optional instructions for what the line says, for example “Call them our billing team.” They replace the default instructions about what to say (who the caller is connected with, about what); the rules stay the same: one short sentence, in the caller’s language, no greeting or question. Empty (default) uses the default instructions. At most 500 characters (counted in UTF-16 code units; most emoji count as two), with surrounding whitespace removed. It can contain dynamic variables such as `{{team_name}}`, filled in when the session starts, and an unknown `{{system.*}}` variable is rejected. Stored apart from `warm_connected_announcement_message` and kept when the mode changes; no effect on cold transfers.

#### warm_connected_announcement_message

Used when `warm_connected_announcement_mode` is `fixed`: the line the agent says word for word to the caller and the destination when they are connected, at most 500 characters (counted in UTF-16 code units; most emoji count as two), with surrounding whitespace removed. It can contain dynamic variables such as `{{team_name}}`, filled in when the session starts, and an unknown `{{system.*}}` variable is rejected. A line that is empty once filled in plays nothing, as if the mode were `off`. Stored apart from `warm_connected_announcement_instructions` and kept when the mode changes; no effect on cold transfers.

#### auth_username

SIP destinations in `warm` mode only: the digest username the destination’s SIP server asks for. The agent places the call to a warm destination itself and answers the server’s 401 or 407 challenge with this username and the stored password. A response that carries it means a password is stored. A `cold` destination sent with it is rejected: a cold transfer hands the call to the caller’s carrier, which dials the destination and never has the credentials. Send null or an empty string to remove the credentials. A destination sent without the field keeps the credentials of the existing destination it replaces (same label, else a renamed one with the same SIP URI) while it stays a warm SIP destination on the same host and port, and loses them otherwise.

#### auth_password

Write-only digest password that goes with `auth_username`. It is stored encrypted and no response ever returns it. Omit it, or send an empty string, to keep the password already stored for a destination with the same SIP host and port and the same `auth_username`. It is required when the destination is new or its host, port or username changed. Sending the password that is already stored changes nothing. A new password takes effect on calls once the agent is published.

## AgentVoicemailDetectionPatch Objects
    
    
    class AgentVoicemailDetectionPatch(APIModel)
    

#### enabled

Whether the agent detects voicemail on outbound phone calls. Default false.

#### action

What the agent does when the call reaches voicemail. `hang_up` (default) ends the call without leaving a message. `leave_message` waits for the greeting to finish, leaves a message and then ends the call. `message_mode` sets how the message is made.

#### message_mode

How the voicemail message is made. It only matters when `action` is `leave_message`. With `generated` the agent’s model writes a short message when the voicemail is recognized, and follows what the system prompt says to leave on a voicemail if it says anything. With `fixed` the agent says `message` word for word. A `fixed` mode with an empty `message` leaves a generated message. Omitted means `generated`, and a read leaves the field out at `generated`.

#### message

The message the agent says word for word in the `fixed` message_mode, at most 2000 characters. A `message` sent without `message_mode: "fixed"` is stored but not said. `{{variable}}` placeholders are filled in for each call. On a call where one of them has no value, or where the text is blank once they are filled in, the agent hangs up without leaving a message. Kept when `message_mode` is `generated` or `action` is `hang_up`. "" clears it, and an empty message is left out of what a read returns.

## AgentOutboundPatch Objects
    
    
    class AgentOutboundPatch(APIModel)
    

#### voicemail_detection

Voicemail detection on outbound phone calls. When it is on and the call reaches a voicemail greeting, the agent does what `action` says. A call screener, a phone menu or a hold queue is not voicemail and does not trigger it. Inbound calls and web and API sessions ignore it. Fields you leave out keep their value.

## AgentEchoGuardPatch Objects
    
    
    class AgentEchoGuardPatch(APIModel)
    

#### web_voice

Voice calls in a browser or app (web widget, SDK, test calls). Null uses the default (on).

#### phone_inbound

Inbound phone calls. Null uses the default (on).

#### phone_outbound

Outbound phone calls. Null uses the default (off).

## AgentTurnDetectorPatch Objects
    
    
    class AgentTurnDetectorPatch(APIModel)
    

#### model

The model that judges the end of the caller’s turn. `fish` is Fish Audio’s turn detection model. It waits for the end of the caller’s thought, so a caller who pauses between two sentences or between groups of digits is less often answered in the middle. `legacy` is the earlier model. It answers sooner after a sentence that sounds complete. The default is `fish`. An account whose agents ran the earlier model before this setting existed has `legacy` as its default, so they behave as they did. An agent that never set the model reads the default, and a new agent is created with it.

## AgentConversationPatch Objects
    
    
    class AgentConversationPatch(APIModel)
    

#### interruption_sensitivity

How much caller speech counts as an interruption while the agent speaks. With `low` the agent stops only for a firm, worded interjection and talks through background noise and short acknowledgements. `balanced` (default) interrupts on normal speech. With `high` the agent stops on the caller’s first word. With `immediate` the agent stops at the caller’s first sound, so backchannels such as “okay” and “yeah” stop it too, and it picks up where it stopped when the caller was only backchanneling or did not take the turn. `immediate` is only available to teams it has been enabled for, other teams get a 403 when they set it.

#### backchannel

The agent’s backchannels: a short “mm-hmm” or “okay” when the caller pauses. Applies to speech engines that backchannel, which is live3 today, and is ignored on the others. Fields you leave out keep their value.

#### reengage

Silence follow-ups: whether the agent speaks up while the caller stays silent, when, what it says, and what happens after the last follow-up. Fields you send replace the stored value, fields you leave out are kept.

#### hangup_farewell_mode

What the agent says before a silence hangup. `off` (default) hangs up without a word, `generated` says a short goodbye, `fixed` says hangup_farewell_message. A `fixed` mode with an empty message falls back to `generated`. If the caller speaks during the goodbye, the call goes on.

#### hangup_farewell_message

The goodbye said verbatim in the `fixed` hangup_farewell_mode, at most 500 characters. `{{variable}}` placeholders are filled in for each session. "" clears it.

#### echo_guard

Echo guard. For the first 3 seconds after the agent first starts talking in a call, the caller cannot interrupt it and anything the caller says while the agent is talking is not heard. This stops the agent’s own voice, echoing back from a speakerphone or laptop, from cutting it off. Per channel: true on, false off, null uses the default (on for web_voice and phone_inbound, off for phone_outbound). Channels you send replace the stored value, null on a channel resets it to the default, channels you leave out are kept. null resets every channel.

#### turn_detector

Turn detector: how the agent decides the caller has finished speaking, so it can answer. Applies to agents whose `voice.engine` is `fish_tts`. It has no effect when `asr.model` is a Fish realtime model (`fish_audio:transcribe-stream-1` or `fish_audio:transcribe-stream-2`), which detects the end of the turn itself. Fields you send replace the stored values, fields you leave out are kept. null on a field, or for the whole object, goes back to the default, which the response reports.

## PressKeysPatch Objects
    
    
    class PressKeysPatch(APIModel)
    

#### enabled

When true, the agent gets two tools on outbound phone calls. `_press_keys` presses phone keys to get through an automated phone menu, and `_skip_turn` stays silent for a turn while a menu or a hold message plays. An agent test on the `phone_outbound` channel has them as well. Inbound calls and web and API sessions ignore it.

## SystemToolsPatch Objects
    
    
    class SystemToolsPatch(APIModel)
    

#### press_keys

Beta. Key presses on outbound phone calls, for calls that reach an automated phone menu before a person. The fields sent are written, the others stay as they are.

## AgentToolsPatch Objects
    
    
    class AgentToolsPatch(APIModel)
    

#### tool_ids

Replaces the attached tool set wholesale. Every id must be an existing tool in the agent’s workspace, else 422.

## ConversationInitWebhookPayload Objects
    
    
    class ConversationInitWebhookPayload(APIModel)
    

#### secret

Optional HMAC-SHA256 signing secret (X-Fish-Webhook-Signature). Write-only: reads report `has_secret` instead of the value. Omit it (or send null) to keep the secret already stored for the same url; send an empty string to remove it.

#### keep_previous_secret_for_seconds

Secret rotation. When `secret` replaces the stored secret, the replaced one keeps signing as a second `v1` for this many seconds (at most 7 days), so your endpoint can switch without dropping a delivery. Omit it to switch at once. With the secret kept, 0 ends an open rotation window and any other value is ignored. Takes effect after the next publish.

#### timeout_seconds

How long the platform waits for the endpoint before connecting the call without its answer.

## PostCallWebhookPayload Objects
    
    
    class PostCallWebhookPayload(APIModel)
    

#### secret

Optional HMAC-SHA256 signing secret (X-Fish-Webhook-Signature). Write-only: reads report `has_secret` instead of the value. Omit it (or send null) to keep the secret already stored for the same url; send an empty string to remove it.

#### keep_previous_secret_for_seconds

Secret rotation. When `secret` replaces the stored secret, the replaced one keeps signing as a second `v1` for this many seconds (at most 7 days), so your endpoint can switch without dropping a delivery. Omit it to switch at once. With the secret kept, 0 ends an open rotation window and any other value is ignored. Takes effect after the next publish.

## AgentWebhooksPatch Objects
    
    
    class AgentWebhooksPatch(APIModel)
    

#### conversation_init

Pre-call webhook for inbound phone calls: called while the call is being set up. The response’s `dynamic_variables` render into the published prompt before the agent speaks. It can also carry `overrides`, `end_user_id`, `metadata` and `llm_extra_body`, same names and shapes as on `POST /v1/agent/sessions`, as an API key with every scope would send them. A field the call cannot use is left out and the call still connects. An override is left out a section at a time (`voice`, `prompt`, …). On a live3 agent with `voice.live3_fallback` `none`, that includes a `voice` override live3 cannot run: the call runs on the agent’s own language and voice. The session detail’s `init_webhook_ignored` lists what was left out and why. An explicit null removes the webhook. Takes effect after the next publish.

#### post_call

Up to 5 endpoints, each receiving every post-call event. Replaces the configured list wholesale; a single object is still accepted and is stored as a one-element list, and null (or an empty list) clears every endpoint. URLs must be unique.

## AgentKnowledgeBasePatch Objects
    
    
    class AgentKnowledgeBasePatch(APIModel)
    

#### enabled

Whether the agent retrieves from its attached sources. Defaults to true when omitted alongside a non-empty knowledge_source_ids; send false explicitly to attach sources without using them yet.

#### knowledge_source_ids

Replaces the attached knowledge sources wholesale. Every id must be an existing knowledge source visible to the agent, else 422: a workspace knowledge source, or this agent’s own private one. Another agent’s private knowledge source is refused. Leaving a private id out only unmounts it from the draft; it is not deleted. To delete it, use `DELETE /v1/agent/knowledge-sources/{source_id}`. The read-only knowledge_sources field returned by GET is not accepted here: remove it before sending a GET knowledge_base back.

## AgentLLMCustomConfig Objects
    
    
    class AgentLLMCustomConfig(APIModel)
    

#### api_key

Sent to your endpoint as the Authorization bearer token; write-only, reads return null. Required when introducing `custom`; omit to keep the stored key when updating.

#### headers

Extra headers sent on every request to your endpoint, such as `x-vercel-protection-bypass`. Reads return the stored map. Omit to keep the stored headers, `{}` clears them.

#### response_timeout_ms

Milliseconds each request waits for your endpoint to start its response (the response headers, not the first token), 1000 to 60000. Past it the request fails as a `timeout` and is sent once more; once the response has started nothing limits it. Default 10000 (10 seconds). Omit to keep the stored value; send 10000 to go back to the default. With `llm.fallback.mode` `manual` the endpoint’s `llm.fallback.primary.ttft_timeout_ms` applies instead.

## AgentLLMParallelPayload Objects
    
    
    class AgentLLMParallelPayload(APIModel)
    

#### kick_in_ms

The agent’s own model keeps the reply if its first token comes within this many milliseconds; past it, this fallback’s reply is used. The other request is cancelled.

## AgentLLMFallbackModel Objects
    
    
    class AgentLLMFallbackModel(APIModel)
    

#### custom

A customer endpoint, with the same rules as `llm.custom`. Omit `api_key` to keep the stored key of the fallback with the same `base_url` and `model`.

#### ttft_timeout_ms

Milliseconds the model gets to start its reply (first text or tool call). Past it, the reply moves to the next fallback model. Not set: defaults to 5000 ms (5 seconds).

#### total_timeout_ms

Milliseconds the model gets to finish its reply. Past it, a reply nothing of which was spoken yet moves to the next fallback model; one already being spoken fails like any failed reply. At least `ttft_timeout_ms` when both are set. Not set: no limit.

#### parallel

First entry only: request this model together with the agent’s own model. Both requests bill their tokens.

## AgentLLMTimeoutsPayload Objects
    
    
    class AgentLLMTimeoutsPayload(APIModel)
    

The agent’s own model’s timeouts, write model. Unset ttft_timeout_ms = 5000 ms (5 seconds); unset total_timeout_ms = no limit. The two are compared only when both are set.

#### ttft_timeout_ms

Milliseconds the model gets to start its reply (first text or tool call). Past it, the reply moves to the next fallback model. Not set: defaults to 5000 ms (5 seconds).

#### total_timeout_ms

Milliseconds the model gets to finish its reply. Past it, a reply nothing of which was spoken yet moves to the next fallback model; one already being spoken fails like any failed reply. At least `ttft_timeout_ms` when both are set. Not set: no limit.

## AgentLLMFallback Objects
    
    
    class AgentLLMFallback(APIModel)
    

#### models

Fallback models in order, 1 to 3. Only with mode `manual`.

#### primary

The agent’s own model’s timeouts. Only with mode `manual`.

## AgentLLMPatch Objects
    
    
    class AgentLLMPatch(APIModel)
    

#### custom

Your own OpenAI-compatible endpoint; mutually exclusive with `model`, explicit null reverts to the platform model. It has no fallback by default: if it keeps failing, the call ends. To have other models answer, set `fallback` to mode `manual` with `models`.

#### fallback

What the agent tries after its model fails. `platform` (default): the platform’s built-in fallback for platform models, none for `custom`. `manual`: `models` in order. `off`: no other model. Replaces the whole fallback; null means `platform`.

## TemplateConfig Objects
    
    
    class TemplateConfig(APIModel)
    

A template’s config in the shape of the body of `PATCH /v1/agent/agents/{agent_id}/config`. Only the settings the template sets are present.

#### mode

What runs the agent’s voice calls. pipeline, the default, chains the agent’s speech recognition (asr), language model (llm) and speech model (voice.engine). realtime puts Fish Audio’s realtime voice model, realtime-1-mini, on the call. One model listens, takes turns, writes the replies and speaks them in the agent’s voice (voice.voice_id), with the agent’s prompt and tools. Under realtime the agent keeps its llm, asr, voice.engine, voice.tts_model and turn-taking settings. They do not act on a realtime call and run the agent’s text conversations, its tests and the calls the realtime model does not take. It runs sessions in every language. A call it cannot take runs as pipeline with the agent’s text-to-speech model. Knowledge base documents are not used on realtime calls.

#### variables

Default values for the {{placeholders}} in the configured text, used when the session supplies none (the map replaces as a whole), and on_missing for a placeholder with neither: keep leaves it as written (default), empty renders it as empty text, reject refuses the session.

## AgentTestSuccessCondition Objects
    
    
    class AgentTestSuccessCondition(APIModel)
    

One natural-language criterion the judge scores on the whole conversation.

## AgentTemplateTest Objects
    
    
    class AgentTemplateTest(APIModel)
    

A simulation test created with the agent. Limits are the agent tests’ (testing/schemas.py); success conditions are the simulation’s own `{name, description}` conditions.

## AgentTemplateContent Objects
    
    
    class AgentTemplateContent(APIModel)
    

#### config

The agent config of the template in this conversation language, in the shape of the body of `PATCH /v1/agent/agents/{agent_id}/config`. Only the settings the template sets are present.

#### tests

Simulation tests that suit an agent made from the template.

## AgentTemplate Objects
    
    
    class AgentTemplate(APIModel)
    

#### version

Starts at 1 and goes up when the template’s fields, text or content change.

#### icon

A lucide icon name.

#### languages

The conversation languages the template has content in, sorted.

#### i18n

The template’s text in each UI language it has. A language may leave a field’s label out, then the `en` label stands in.

#### fields

The values to give when creating an agent from the template.

#### content

What an agent made from the template has, by conversation language.

## AgentTemplateSummary Objects
    
    
    class AgentTemplateSummary(APIModel)
    

#### version

Starts at 1 and goes up when the template’s fields, text or content change.

#### icon

A lucide icon name.

#### languages

The conversation languages the template has content in, sorted.

#### i18n

Name, description and tags in each UI language the template has.

## AgentTestReferencedTool Objects
    
    
    class AgentTestReferencedTool(APIModel)
    

Tool the runner should (or should not) observe on the next turn. A webhook or client tool is referenced by its library id, an integration tool by “<provider_key>:<tool_name>” (for example “google_calendar:create_event”), a system tool by its tool name (for example “_end_call”). `name` may be left out for a system tool.

## AgentTestParamMatcher Objects
    
    
    class AgentTestParamMatcher(APIModel)
    

How one tool argument is compared: exact string equality, a regular expression searched in the value, or mere presence. Regexes are JavaScript without flags, mock conditions run in the runtime as written and assertions are translated to Python for scoring.

## AgentTestToolCallAssertion Objects
    
    
    class AgentTestToolCallAssertion(APIModel)
    

The agent must have called this tool, optionally with matching arguments, between min_calls and max_calls times (calls that match).

## AgentTestSimulationAssertions Objects
    
    
    class AgentTestSimulationAssertions(APIModel)
    

Deterministic checks run before the judge, no LLM involved.

## AgentTestToolMock Objects
    
    
    class AgentTestToolMock(APIModel)
    

A canned result for one library or integration tool, optionally gated on the call arguments. A system tool takes no mock.

## AgentTestToolMocks Objects
    
    
    class AgentTestToolMocks(APIModel)
    

all: every tool answers from a mock, except real_tools, which run for real. selected: only the listed tools do, the rest follow fallback. none: every tool hits its real endpoint.

## AgentTestSimulationContext Objects
    
    
    class AgentTestSimulationContext(APIModel)
    

The run’s platform context switches, the agent config’s `context` section for a test. Off so a date pinned in the prompt holds.

## AgentTestJudge Objects
    
    
    class AgentTestJudge(APIModel)
    

The model that judges a `next_reply` or `simulation` test, and how much it reasons before its verdict.

#### model

One of the models `GET /v1/agent/llm-models` lists with `test_judge`.

#### reasoning_level

One of the levels `test_judge.reasoning_levels` lists for the model. Null reasons at the model’s default level.

## AgentTest Objects
    
    
    class AgentTest(APIModel)
    

#### folder_id

The test folder the test is in (`/v1/agent/test-folders`), null outside any folder.

#### channel

The channel a Single Turn or Tool test plays. null is web_voice. A Simulation test has its own in simulation.channel.

#### judge

The judge of a `next_reply` or `simulation` test. Null follows the workspace’s Tests settings (`GET /v1/agent/test-settings`). A `tool` test has no judge, it is null there.

#### agent_ids

Agents this test is attached to.

## AgentTestRunPlatformFee Objects
    
    
    class AgentTestRunPlatformFee(APIModel)
    

#### rate_usd

USD per agent reply.

#### amount_usd

`agent_replies` times `rate_usd`.

## AgentTestRunLLMCharge Objects
    
    
    class AgentTestRunLLMCharge(APIModel)
    

#### participant

Whose tokens: the agent, the simulated user, or the judge.

#### amount_usd

What these tokens charged, in USD.

## AgentTestRunUsage Objects
    
    
    class AgentTestRunUsage(APIModel)
    

#### cost_usd

What the run was charged in USD. `0` on a finished run that is not charged. Null until the run’s charge is settled.

#### platform_fee

The fee per agent reply. Null unless charged.

#### llm

LLM tokens, one entry per participant and model, by token category. With `platform_fee` they add up to `cost_usd`. Empty unless charged.

## AgentTestToolCallRecord Objects
    
    
    class AgentTestToolCallRecord(APIModel)
    

One tool the agent invoked in a test run, as the runtime recorded it.

## AgentTestSimulationResult Objects
    
    
    class AgentTestSimulationResult(APIModel)
    

The simulation run’s result: what was said, what the agent called, the deterministic assertions and the judge’s per-condition verdicts.

## AgentTestMockGap Objects
    
    
    class AgentTestMockGap(APIModel)
    

Calls of one tool the test prepared no answer for. A run with a gap never passes cleanly: it fails with needs_review.

## AgentTestBatchRun Objects
    
    
    class AgentTestBatchRun(APIModel)
    

A run as a batch lists it: the run detail without its turn results.

#### repeat_index

Which repeat of the test in its batch this run is.

#### needs_review

The judge could not decide, or a tool call had no mock answer.

#### judge

The model that judged the run and the reasoning level it judged at. Null on a `tool` test, which has no judge, on a run that ended before its judge was asked, and on `next_reply` runs from before the field existed. Simulation runs from before the judge could be chosen have a null level.

#### agent_reply

The reply a scripted test judged.

#### config_hash

The agent draft’s config hash the run tested.

#### channel

The channel the run played.

## AgentTestBatch Objects
    
    
    class AgentTestBatch(APIModel)
    

#### name

The name of the batch, null when it has none.

#### status

running until every run has finished.

#### run_count

Every run of the batch, one per test and repeat. It is `queued` \+ `running` \+ `passed` \+ `failed` \+ `errors` \+ `cancelled`.

#### queued

Runs that have not started.

#### running

Runs in progress.

#### errors

Runs in status `error`, which finished without a verdict.

#### cancelled

Runs in status `cancelled`. They are not counted in `errors`.

#### pass_rate

passed / (passed + failed), null until a run passed or failed. Runs without a verdict (`error`, `cancelled`) never judged the agent and are left out.

#### cancelled_at

When the batch was first cancelled, null if it never was.

#### trigger_source

Where the batch was started: the console or the API.

#### created_at

When the first run was created.

#### finished_at

When the last run finished, null until the batch completed.

#### runs

The runs of the batch. The list is empty where the runs are left out, with `include_runs=false` and in the answers to a cancel and to an update.

## AgentTestBatchSummary Objects
    
    
    class AgentTestBatchSummary(APIModel)
    

#### name

The name of the batch, null when it has none.

#### status

running until every run has finished.

#### run_count

Every run of the batch, one per test and repeat. It is `queued` \+ `running` \+ `passed` \+ `failed` \+ `errors` \+ `cancelled`.

#### queued

Runs that have not started.

#### running

Runs in progress.

#### errors

Runs in status `error`, which finished without a verdict.

#### cancelled

Runs in status `cancelled`. They are not counted in `errors`.

#### pass_rate

passed / (passed + failed), null until a run passed or failed. Runs without a verdict (`error`, `cancelled`) never judged the agent and are left out.

#### cancelled_at

When the batch was first cancelled, null if it never was.

#### trigger_source

Where the batch was started: the console or the API.

#### created_at

When the first run was created.

#### finished_at

When the last run finished, null until the batch completed.

## AgentTestRunModels Objects
    
    
    class AgentTestRunModels(APIModel)
    

#### agent

The model the agent draft was configured with when the run started, as `llm.model` names it; on a custom LLM the model name of its endpoint. A run recorded before the configured model was kept gives the model name it stored: as stored on a custom LLM, a model id where it maps to one, otherwise null.

#### simulated_user

The model id that played the simulated user. Null when the run did not get as far as naming it.

## AgentTestSingleStepResult Objects
    
    
    class AgentTestSingleStepResult(APIModel)
    

A Single Turn or Tool run’s tested turn: what the agent said and the tools it ran, in the entries a simulation result has.

## AgentTestSnapshot Objects
    
    
    class AgentTestSnapshot(APIModel)
    

A test as the public API reads it, less the agents it is attached to. A run keeps one from when it started.

#### folder_id

The test folder the test is in (`/v1/agent/test-folders`), null outside any folder.

#### channel

The channel a Single Turn or Tool test plays. null is web_voice. A Simulation test has its own in simulation.channel.

#### judge

The judge of a `next_reply` or `simulation` test. Null follows the workspace’s Tests settings (`GET /v1/agent/test-settings`). A `tool` test has no judge, it is null there.

## AgentTestRun Objects
    
    
    class AgentTestRun(APIModel)
    

#### repeat_index

Which repeat of the test in its batch this run is.

#### needs_review

The judge could not decide, or a tool call had no mock answer.

#### judge

The model that judged the run and the reasoning level it judged at. Null on a `tool` test, which has no judge, on a run that ended before its judge was asked, and on `next_reply` runs from before the field existed. Simulation runs from before the judge could be chosen have a null level.

#### agent_reply

The reply a scripted test judged.

#### config_hash

The agent draft’s config hash the run tested.

#### channel

The channel the run played.

#### models

The models a `simulation` run played with. Null on a `next_reply` or `tool` run: the judge is in `judge`, and the agent’s own model is the one in its configuration.

#### next_reply_result

What the agent said and the tools it ran in the tested turn of a `next_reply` run, in the entries of `simulation_result`. A `tool` or `simulation` run, and a run that has not executed (queued, failed to prepare, cancelled before it started), have null.

#### tool_result

What the agent said and the tools it ran in the tested turn of a `tool` run, in the entries of `simulation_result`. A `next_reply` or `simulation` run, and a run that has not executed, have null. A tool call’s `mocked` is null: a single-step run does not report mocks.

#### test_snapshot

The test as it was when the run started, as `GET /v1/agent/tests/{test_id}` reads a test, without `agent_ids`. Dynamic variables stay the `{{name}}` placeholders the test holds. Compare the snapshots of two runs to see what changed in the test between them. It stays after the test is deleted. null on a run from before snapshots were kept.

## AgentTestRunSummary Objects
    
    
    class AgentTestRunSummary(APIModel)
    

#### repeat_index

Which repeat of the test in its batch this run is.

#### needs_review

The judge could not decide, or a tool call had no mock answer.

#### judge

The model that judged the run and the reasoning level it judged at. Null on a `tool` test, which has no judge, on a run that ended before its judge was asked, and on `next_reply` runs from before the field existed. Simulation runs from before the judge could be chosen have a null level.

## AgentTestSettings Objects
    
    
    class AgentTestSettings(APIModel)
    

The Tests settings of a workspace, shared by every test in it.

#### workspace_id

The workspace these settings belong to.

#### judge

The judge of a Single Turn or Simulation test that names no `judge` of its own, with the reasoning level it judges at. Always the judge such a test is judged by.

#### judge_is_default

True while the workspace has not set `judge` and reads the platform default.

## AgentTestSummary Objects
    
    
    class AgentTestSummary(APIModel)
    

#### folder_id

The test folder the test is in (`/v1/agent/test-folders`), null outside any folder.

#### agent_ids

Agents this test is attached to.

## AgentTestTool Objects
    
    
    class AgentTestTool(APIModel)
    

#### id

The id to reference in tests. Webhook and client tools use their tool id, integration tools use <provider_key>:<tool_name>, system tools use their tool name, such as _end_call.

#### provider_key

The integration provider, integration tools only.

#### writes

An integration tool that changes data. It cannot run for real in a test.

#### has_own_mock

The tool answers from its own mock when a simulation mocks every tool and the test has no entry for it. Always true for a system tool, which never takes a mock.

#### expects_response

False for a client tool that does not wait for an answer, which cannot be mocked.

#### available_on_phone

False for client tools, which need a client and never run on phone calls.

#### channels

The channels the agent has the tool on. Client tools are on web_voice only, _transfer_call on the two phone channels, _press_keys and _skip_turn on phone_outbound.

## ToolHeader Objects
    
    
    class ToolHeader(APIModel)
    

#### value

Header value; null for write-only headers: the credential kinds (authorization_bearer / authorization_basic) and custom headers whose name looks like a credential (containing auth, token, secret, password, cookie, signature, credential, bearer, jwt, api-key or a standalone key).

#### has_secret

Whether a write-only header has a stored value; the value itself is never returned.

## AgentToolPreToolSpeech Objects
    
    
    class AgentToolPreToolSpeech(APIModel)
    

#### message

What to say. Required, and only used, when `mode` is `static`.

## AgentWebhookToolSigningStatus Objects
    
    
    class AgentWebhookToolSigningStatus(APIModel)
    

Request signing state of a webhook tool. Secret values never appear in reads: the rotate call returns the new secret once.

#### enabled

Whether requests carry `X-Fish-Webhook-Signature` (HMAC-SHA256 over `{t}.{body}`, the post-call webhook scheme).

#### previous_secret_expires_at

Set while the rotated-out secret still signs as a second `v1`; null once it expired or was revoked.

## AgentToolWarning Objects
    
    
    class AgentToolWarning(APIModel)
    

#### code

`parameters_not_sent`: the tool sends a request body but has no `body_template`, and these parameters appear in neither `url` nor `headers`, so they never reach the endpoint.

#### parameters

Names of the parameters the endpoint will not receive.

## AgentTool Objects
    
    
    class AgentTool(APIModel)
    

#### used_by

How many agents reference this tool in their draft configuration.

#### arguments

Older shape of `parameters`: each entry becomes a required string parameter. Mutually exclusive with `parameters` in one request. Reads return both, `arguments` being the string parameters of the schema.

#### parameters

Call parameters as a JSON Schema object (draft 2020-12): `type: object` (filled in when omitted), `properties`, `required`. Standard meaning throughout: `required` means the key must be present, `type: ["string", "null"]` allows null, `minLength: 1` makes a string non-empty, `enum` and `pattern` constrain the value, `default` fills a key the model left out. Mutually exclusive with `arguments` in one request. A tool created with `parameters` starts in `parameter_mode: strict`.

#### parameter_mode

Whether the agent runtime checks each call’s arguments against `parameters` before running the tool. `legacy` (the default for tools created with `arguments`, and every tool from before this field existed): no check, the model’s arguments run as sent. `strict` (the default for tools created with `parameters`): a call that does not satisfy the schema is refused and the model is told to ask the caller for the missing information, and the LLM provider’s constrained decoding is turned on where the model supports it (OpenAI models and a custom OpenAI-compatible endpoint receive the tool with `strict: true`, Gemini on the platform’s native channel runs validated function calling). Changing `parameters` never changes the mode, and the mode can be changed on its own.

#### pre_tool_speech

What the caller hears as this tool starts, when the agent’s own reply has not said anything yet. `auto` (the default for a new tool): the platform decides for each call whether a line is worth saying, and the model writes the line when one is said. `static`: the agent says `message` as written (required, one language). `off`: nothing (what a tool created before this field reads as). Applies to blocking webhook tools and to client tools with `expects_response: true`. It is stored but not used for other tools.

#### signing

Request signing state. Secrets are write-only: rotate returns the new one once.

#### warnings

Problems with a saved tool that do not stop it from being saved. Empty when there are none.

## AgentToolSigningSecret Objects
    
    
    class AgentToolSigningSecret(APIModel)
    

#### secret

The new signing secret. Store it now: it is never returned again.

## AgentToolSummary Objects
    
    
    class AgentToolSummary(APIModel)
    

#### used_by

How many agents reference this tool in their draft configuration.

## AgentToolTestResult Objects
    
    
    class AgentToolTestResult(APIModel)
    

Result of one real request to a webhook tool’s endpoint. A failure to reach your endpoint is reported in `error`, not as an HTTP error.

#### status_code

HTTP status your endpoint returned; null when it was never reached.

#### status_text

Reason phrase that came with the status, if any.

#### latency_ms

Time from sending the request to the response, in milliseconds.

#### response_body

Response body as text, cut to a size limit (see `response_truncated`).

#### response_headers

Response headers from your endpoint.

#### response_truncated

True when `response_body` was cut because the response was larger than the limit.

#### error

Short reason when the request could not be completed; null when your endpoint answered.

## AgentVersion Objects
    
    
    class AgentVersion(APIModel)
    

#### is_live

Whether this is the version new sessions run. Exactly one version of an agent is live, and after a rollback it is not necessarily the highest version_number.

#### config

The immutable configuration snapshot this version pinned at publish time.

## AgentWidget Objects
    
    
    class AgentWidget(APIModel)
    

Display config for the embeddable `<fish-agent>` widget. Served without authentication for public agents; HTML attributes on the embed tag override every field. Grows alongside the Builder widget tab (greeting, policy switches, styles) — additions only, never renames.

#### avatar

Custom avatar for the widget: either a two-color gradient orb or an HTTPS image URL. Null when the widget uses its built-in default orb.

## WebhookSession Objects
    
    
    class WebhookSession(APIModel)
    

#### callback_at

When to call again, UTC with a `Z` suffix.

#### caller_number

E.164. An empty string on web sessions and when the number is withheld.

#### batch_call_id

Reserved. Always null today.

#### campaign

The campaign that placed the call. Null on every other session.

#### started_at

UTC with a `Z` suffix. The sessions API writes the same instant with an offset.

#### id

Deprecated: use `session_id`.

#### branch_id

Deprecated: an internal identifier, safe to ignore.

#### conversation_started_at

Deprecated: use `started_at`.

#### conversation_ended_at

Deprecated: use `ended_at`.

## WebhookAnalysis Objects
    
    
    class WebhookAnalysis(APIModel)
    

#### output_limit_reached

The analysis reached its output length limit. Completed entries are kept; unreached data fields are null and unreached criteria are `unknown`.

## CallAnalyzedEvent Objects
    
    
    class CallAnalyzedEvent(APIModel)
    

#### event_id

The same on every endpoint and every retry of this event. Use it to drop duplicates.

#### items

The timeline of the call, as in `GET /v1/agent/sessions/{session_id}`. Null when it could not be read.

## CallEndedEvent Objects
    
    
    class CallEndedEvent(APIModel)
    

#### event_id

The same on every endpoint and every retry of this event. Use it to drop duplicates.

#### ended_reason

The same value as `session.end_reason`. Null in the rare case it is not settled at delivery time.

#### llm_endpoint_errors

Failures of your custom LLM endpoint during the session. Empty on platform models, null when they could not be read.

#### engine_fallbacks

Each time the session did not speak with the speech engine or voice the agent is set up with, oldest first. Empty when it spoke as the agent is set up, null when they could not be read.

#### llm_fallbacks

Every move of a reply to another model, oldest first, including any whose `call.llm_fallback` did not arrive. Empty when the session stayed on its own model, null when they could not be read.

## InboundCall Objects
    
    
    class InboundCall(APIModel)
    

#### caller_number

E.164. An empty string when the caller’s number is withheld.

#### dialed_number

E.164.

#### call_sid

Twilio’s CallSid. An empty string when the call did not come through a Twilio number.

#### session_id

The id the call’s session gets once the call connects.

## CallLlmFallbackEvent Objects
    
    
    class CallLlmFallbackEvent(APIModel)
    

#### event_id

The same on every endpoint and every retry of this event. Use it to drop duplicates.

## CallingWindow Objects
    
    
    class CallingWindow(APIModel)
    

Some weekdays, from `start` up to `end` on the local clock.

#### end

Later than `start` on the same day. 24:00 is midnight.

## CallingHours Objects
    
    
    class CallingHours(APIModel)
    

#### timezone

The campaign’s time zone, an IANA name.

#### contact_timezone

Which clock each contact’s calling hours are read on. `infer`: the contact’s own `timezone`, else the zones its number can be in, else the campaign’s. `provided`: the contact’s own `timezone`, else the campaign’s. `campaign`: the campaign’s for everyone.

#### excluded_dates

Dates no call is placed on, each written YYYY-MM-DD and read on the same clock as the windows.

## CampaignRetry Objects
    
    
    class CampaignRetry(APIModel)
    

#### after_seconds

Seconds after the call before it ended.

## CampaignNextCall Objects
    
    
    class CampaignNextCall(APIModel)
    

#### at

The earliest instant of the call, moved into the calling hours.

#### callback

The contact asked to be called back.

#### reason

Why the next call waits: `calling_hours`, `redial`, `callback` or `scheduled`.

#### timezone

The IANA time zone(s) that govern the next call’s calling hours.

## Campaign Objects
    
    
    class Campaign(APIModel)
    

#### outcomes_judging

Calls answered earlier are being sorted: the ones never sorted, after `outcomes` changed, or the ones agents.campaigns.rejudge_outcomes sorts again. The report moves until it is false.

#### pause_reason

Paused only: `manual`, or the reason a dial was refused with, as on the phone calls API.

#### stop_reason

Stopped only: `manual` or `end_at_reached`.

#### next_call

Running with no call under way (or draft with contacts on read and update): the earliest call the campaign waits for. Null when a contact is due now.

## CampaignCall Objects
    
    
    class CampaignCall(APIModel)
    

One call to a contact. The values are the session’s.

#### voicemail_message_left

True when a voicemail answered and the agent said its voicemail message to it. False on a voicemail it hung up on and on every other answered call. Null on a call that was not answered or has not been read yet.

## CampaignContactOutcome Objects
    
    
    class CampaignContactOutcome(APIModel)
    

#### id

The id of one of the campaign’s outcomes, `other` (the call fits none of them) or `do_not_call` (the person asked not to be called again).

#### name

Null for `other` and `do_not_call`.

## CampaignContactAnalysis Objects
    
    
    class CampaignContactAnalysis(APIModel)
    

The post-call analysis of the contact’s last call a person answered.

## CampaignContact Objects
    
    
    class CampaignContact(APIModel)
    

#### resolved_timezone

The IANA time zone(s) this contact’s calling hours are read on.

#### next_attempt_at

Pending only: the earliest instant of the next call, moved into the calling hours.

#### outcome

What the contact’s last call a person answered was sorted into. Null when nobody answered yet, the campaign has no outcomes and the person did not ask to be left alone, the call is not sorted yet, or its content is past its retention.

#### fields

The campaign’s `contact_fields` on that same call, by name.

## CampaignContactSummary Objects
    
    
    class CampaignContactSummary(APIModel)
    

#### resolved_timezone

The IANA time zone(s) this contact’s calling hours are read on.

#### next_attempt_at

Pending only: the earliest instant of the next call, moved into the calling hours.

#### outcome

What the contact’s last call a person answered was sorted into. Null when nobody answered yet, the campaign has no outcomes and the person did not ask to be left alone, the call is not sorted yet, or its content is past its retention.

#### fields

The campaign’s `contact_fields` on that same call, by name.

## CampaignContactRejection Objects
    
    
    class CampaignContactRejection(APIModel)
    

#### index

The row’s position in `contacts`, from 0.

#### contact_id

`duplicate`: the contact already there.

#### variables

`missing_dynamic_variables`: the names.

## CampaignOutcomesOutdated Objects
    
    
    class CampaignOutcomesOutdated(APIModel)
    

Calls sorted under other outcomes than the campaign holds now. In a report: the ones that can be sorted again, and what that would cost. From agents.campaigns.rejudge_outcomes: the ones it sorts again, and what it charged.

#### calls

The number of these calls, at most one for each contact. 0 when there is none, once you had them sorted again, and once the outcomes are put back as they were when the calls were sorted.

#### rate_usd

USD for one call sorted again.

#### amount_usd

In a report, `calls` times `rate_usd`. From agents.campaigns.rejudge_outcomes, what was charged.

## CampaignCallResultCount Objects
    
    
    class CampaignCallResultCount(APIModel)
    

#### result

`conversation`: a person answered. `voicemail_message`: a voicemail answered and the agent left its message. `voicemail`: a voicemail answered and the agent hung up. `no_conversation`: answered with nothing to read. `in_progress`: no result yet.

## CampaignAttemptCount Objects
    
    
    class CampaignAttemptCount(APIModel)
    

#### attempt

Which call to its contact, from 1.

#### conversations

The calls a person answered.

## CampaignHourCount Objects
    
    
    class CampaignHourCount(APIModel)
    

#### hour

The hour the calls started in, on each contact’s own clock.

#### conversations

The calls a person answered.

## CampaignFunnelCounts Objects
    
    
    class CampaignFunnelCounts(APIModel)
    

#### steps

Each with the contacts at that step or a later one.

## CampaignOutcomeCounts Objects
    
    
    class CampaignOutcomeCounts(APIModel)
    

The contacts a person answered, by what their last such call was sorted into. Each is in one place.

#### other

Answered contacts in none of the campaign’s outcomes, the ones not sorted yet among them.

#### do_not_call

Answered contacts who asked not to be called again.

#### outdated

The calls sorted under other outcomes than the campaign holds now. agents.campaigns.rejudge_outcomes sorts them again.

## CampaignNotAnsweredCount Objects
    
    
    class CampaignNotAnsweredCount(APIModel)
    

#### called

Whether a call was placed to them.

## CampaignReport Objects
    
    
    class CampaignReport(APIModel)
    

What a campaign’s calls reached and what came of its contacts. A removed contact leaves the contact counts. One removed after the content of its call was gone stays in them: what it was counted as cannot be taken out any more. The calls of a removed contact stay in the call counts.

#### called

Contacts called at least once.

#### answered

Contacts a person answered at least once, whatever their status now: one waiting for a callback and one who asked not to be called again are among them.

#### call_results

The calls by what they reached. A result no call has is left out.

#### calls_by_attempt

The calls by which call to their contact they were. Calls with no result yet are left out.

#### calls_by_hour

The calls by the hour they started in. Calls with no result yet, and hours with no call, are left out.

#### analysis_fields

The data fields of the agent’s published post-call analysis: what the campaign’s `contact_fields` can name.

#### not_answered

The contacts no person has answered, by whether a call was placed to them and by their status. With `answered` they are every contact of the campaign.

## DoNotCallAddResult Objects
    
    
    class DoNotCallAddResult(APIModel)
    

#### added

Numbers put on the list by this request.

#### already_listed

Numbers that were on it already.

#### invalid

Values that are not phone numbers in E.164, as sent.

## DoNotCallEntry Objects
    
    
    class DoNotCallEntry(APIModel)
    

#### phone_number

The number, in E.164.

#### source

How the number got on the list. `call`: the person asked not to be called again during an outbound call. `manual`: added in the console. `api`: added through this API.

#### session_id

The call the request was made in (`call`).

#### created_by

The user who added it (`manual`).

#### created_at

When it was added, UTC.

## DoNotCallRemoveResult Objects
    
    
    class DoNotCallRemoveResult(APIModel)
    

#### removed

Numbers taken off the list.

#### not_listed

Numbers that were not on it.

#### invalid

Values that are not phone numbers in E.164, as sent.

## IntegrationCredential Objects
    
    
    class IntegrationCredential(APIModel)
    

Static-credential providers: what the connect form asks for.

## IntegrationOption Objects
    
    
    class IntegrationOption(APIModel)
    

A provider-declared switch the dashboard renders without knowing the provider: connect options are stored in connection settings, attachment options in the agent attachment settings, both under `key`.

## KnowledgeSource Objects
    
    
    class KnowledgeSource(APIModel)
    

#### folder_id

The knowledge folder this source is in; null at the root. Folders are managed with `/v1/agent/knowledge-folders`.

#### revision_number

Increments every time the content is replaced. Drafts always use the newest revision; published versions pin the revision current at publish time.

#### source_url

The web page this source was imported from; null for a source made from an uploaded file. Its text is what the page held when it was last read, and agents.knowledge.sources.refresh reads it again.

#### last_fetched_at

When the web page at `source_url` was last read, whether or not its text had changed. Null for a source made from a file.

#### refresh_frequency

How often the web page at `source_url` is read again by itself. `off` (the default) reads it only when agents.knowledge.sources.refresh is called. While it is `daily` or `weekly`, sessions use the source’s newest text without the agent being published again: see `knowledge_base.knowledge_sources[].follows_latest` on the agent config. Always `off` for a source made from a file.

#### next_refresh_at

When the page is read next by the automatic refresh. Null while `refresh_frequency` is `off`, and while the refresh is paused after five failed reads in a row (`refresh_error` then says why). Refreshing by hand, or setting `refresh_frequency` again, resumes it.

#### refresh_error

Why the last automatic read of the page did not replace the source’s text, which stays what it was. Null after a read that worked.

#### content

The full current text content.

## KnowledgeSourceSummary Objects
    
    
    class KnowledgeSourceSummary(APIModel)
    

#### folder_id

The knowledge folder this source is in; null at the root. Folders are managed with `/v1/agent/knowledge-folders`.

#### revision_number

Increments every time the content is replaced. Drafts always use the newest revision; published versions pin the revision current at publish time.

#### source_url

The web page this source was imported from; null for a source made from an uploaded file. Its text is what the page held when it was last read, and agents.knowledge.sources.refresh reads it again.

#### last_fetched_at

When the web page at `source_url` was last read, whether or not its text had changed. Null for a source made from a file.

#### refresh_frequency

How often the web page at `source_url` is read again by itself. `off` (the default) reads it only when agents.knowledge.sources.refresh is called. While it is `daily` or `weekly`, sessions use the source’s newest text without the agent being published again: see `knowledge_base.knowledge_sources[].follows_latest` on the agent config. Always `off` for a source made from a file.

#### next_refresh_at

When the page is read next by the automatic refresh. Null while `refresh_frequency` is `off`, and while the refresh is paused after five failed reads in a row (`refresh_error` then says why). Refreshing by hand, or setting `refresh_frequency` again, resumes it.

#### refresh_error

Why the last automatic read of the page did not replace the source’s text, which stays what it was. Null after a read that worked.

## LLMTokenRates Objects
    
    
    class LLMTokenRates(APIModel)
    

#### input

Input tokens neither read from nor written to the prompt cache.

#### cache_read

Input tokens read from the prompt cache.

#### cache_write_5m

Input tokens written to the prompt cache. Null when the model has no cache write charge.

#### output

Output tokens, reasoning tokens included.

## LLMLongContextRates Objects
    
    
    class LLMLongContextRates(APIModel)
    

#### over_prompt_tokens

A request whose prompt is larger than this many tokens bills at these rates. The prompt is its input, cache read and cache write tokens together.

## LLMTestJudgeLevel Objects
    
    
    class LLMTestJudgeLevel(APIModel)
    

#### default

The level the model judges at when a judge names none.

## LLMTestJudge Objects
    
    
    class LLMTestJudge(APIModel)
    

#### reasoning_levels

The reasoning levels a judge of this model may name.

## LLMModel Objects
    
    
    class LLMModel(APIModel)
    

#### id

The model id, as set in `llm.model` on an agent’s config.

#### included_in_conversation_rate

Whether the conversation rate covers this model’s tokens. When true, a conversation on the model has no LLM charge, and its rates apply where no conversation rate is charged, such as Simulation tests.

#### usd_per_million_tokens

What the model’s tokens cost in USD per one million tokens, by token category, as decimal strings.

#### long_context

Rates that replace `usd_per_million_tokens` on a request with a long prompt. Null when the model has no such tier.

#### reference_latency_ms

A reference time to the model’s first token on a voice turn, in milliseconds. It is a measured median for comparing models, and the latency of a call varies with its prompt and the time of day. Null when the model has no measurement.

#### max_system_prompt_tokens

The longest `prompt.system_prompt` an agent on this model can save, in o200k_base tokens. A longer one is rejected with 422.

#### test_judge

How the model judges `next_reply` and `simulation` tests, as the `judge` of a test or of a workspace’s Tests settings. Null when it cannot judge them.

## PhoneCallDialFinishedEvent Objects
    
    
    class PhoneCallDialFinishedEvent(APIModel)
    

#### event_id

The same on every endpoint and every retry of this event. Use it to drop duplicates.

#### answered_by

Nobody has spoken yet, so `unknown` on an answered call. Null when the call was not answered. `call.analyzed` carries the final value.

## WhatsAppSettings Objects
    
    
    class WhatsAppSettings(APIModel)
    

The four switches of a WhatsApp number, always all present.

#### calling_enabled

Whether the number takes WhatsApp calls. Changing it also turns calling on or off at Meta, and Meta may refuse (Business Verification, messaging limit).

#### messaging_enabled

Whether the agent replies to WhatsApp messages sent to this number.

#### audio_reply_enabled

Reply to messages with a voice note instead of text. Off by default.

#### typing_indicator_enabled

Show the typing indicator while the agent prepares a reply.

## PhoneNumber Objects
    
    
    class PhoneNumber(APIModel)
    

#### phone_number

E.164, e.g. +14155550123.

#### agent_id

Inbound calls route to this agent; unbound numbers ring busy.

#### transfer_caller_id

Managed `twilio` numbers: the caller ID a transfer target sees, on cold and warm transfers alike. `agent_number` shows this number, `original_caller` shows the caller’s own number (a warm transfer falls back to this number when the caller withholds theirs). `null` for imported `sip` numbers, whose carrier decides.

#### cold_transfer_use_original_caller

Deprecated, read `transfer_caller_id`. True when it is `original_caller`.

#### cold_transfer_use_original_caller_effective

Deprecated, read `caller_id_sync_status`. Whether the carrier has confirmed the original caller policy for cold transfers, `null` while unknown.

#### caller_id_sync_status

`synced` once the carrier confirmed the policy, `pending` while it is being applied, `error` when the last attempt failed (send `retry_caller_id_sync`), `carrier_managed` for imported `sip` numbers.

#### caller_id_sync_error

Why the last synchronization failed; empty otherwise.

#### status_reason

Why the number is in `error`, `null` in every other status. `out_of_credit` means the API credit balance could not pay the number’s monthly fee, so the number is suspended and refuses calls. Top up API credit and it resumes by itself. A number left unpaid for 30 days is released, see `unpaid_release_at`. The team’s owner and admins get an email when the number is suspended, a week before its release, and once it was released. `provisioning_failed` means buying or importing the number did not finish and it cannot take calls. Release it, then buy or import the number again. `released_by_carrier` means the carrier took the number back, so it can no longer place or take calls, and its monthly fee has stopped. Release it and buy another number. More values may be added, so treat an unknown one as a generic error.

#### unpaid_release_at

When the number is released if its fee is still unpaid, set while `status_reason` is `out_of_credit`. The first daily check after this time releases it. `null` for every other number.

#### status_detail

What failed when status is `error`; empty otherwise.

#### supports_outbound

Whether the number can place calls (outbound and warm-transfer consult legs): managed `twilio` always, imported `sip` only when a termination was configured.

#### termination_uri

Imported `sip` numbers: the customer trunk’s termination host.

#### inbound_auth_username

Imported `sip` numbers: the inbound digest username. Passwords are never echoed.

#### inbound_allowed_addresses

Imported `sip` numbers: allowed source IPs/CIDRs.

#### termination_transport

Imported `sip` numbers: termination transport.

#### termination_auth_username

Imported `sip` numbers: the termination digest username. Passwords are never echoed.

#### termination_headers

Imported `sip` numbers: custom SIP headers added to every outbound INVITE through the termination.

#### whatsapp_phone_number_id

`whatsapp` numbers: the phone number id at Meta (the one in the Meta app’s WhatsApp settings). `null` for every other provider.

#### whatsapp_account_id

`whatsapp` numbers: id of the WhatsApp account (WABA connection) this number belongs to. `null` for every other provider.

#### whatsapp_settings

`whatsapp` numbers: the four switches, all keys always present (a key never set reads as its default: calling, messaging and typing indicator on, audio reply off). Change them with `PATCH /v1/agent/phone-numbers/{phone_number_id}`. `null` for every other provider.

#### sip_origination_uri

Imported `sip` numbers: point your trunk’s origination (inbound calls) at this address. `null` for other numbers.

## PhoneNumberSummary Objects
    
    
    class PhoneNumberSummary(APIModel)
    

#### phone_number

E.164, e.g. +14155550123.

#### agent_id

Inbound calls route to this agent; unbound numbers ring busy.

#### transfer_caller_id

Managed `twilio` numbers: the caller ID a transfer target sees, on cold and warm transfers alike. `agent_number` shows this number, `original_caller` shows the caller’s own number (a warm transfer falls back to this number when the caller withholds theirs). `null` for imported `sip` numbers, whose carrier decides.

#### caller_id_sync_status

`synced` once the carrier confirmed the policy, `pending` while it is being applied, `error` when the last attempt failed (send `retry_caller_id_sync`), `carrier_managed` for imported `sip` numbers.

#### caller_id_sync_error

Why the last synchronization failed; empty otherwise.

#### status_reason

Why the number is in `error`, `null` in every other status. `out_of_credit` means the API credit balance could not pay the number’s monthly fee, so the number is suspended and refuses calls. Top up API credit and it resumes by itself. A number left unpaid for 30 days is released, see `unpaid_release_at`. The team’s owner and admins get an email when the number is suspended, a week before its release, and once it was released. `provisioning_failed` means buying or importing the number did not finish and it cannot take calls. Release it, then buy or import the number again. `released_by_carrier` means the carrier took the number back, so it can no longer place or take calls, and its monthly fee has stopped. Release it and buy another number. More values may be added, so treat an unknown one as a generic error.

#### unpaid_release_at

When the number is released if its fee is still unpaid, set while `status_reason` is `out_of_credit`. The first daily check after this time releases it. `null` for every other number.

#### status_detail

What failed when status is `error`; empty otherwise.

#### supports_outbound

Whether the number can place calls (outbound and warm-transfer consult legs): managed `twilio` always, imported `sip` only when a termination was configured.

#### termination_uri

Imported `sip` numbers: the customer trunk’s termination host.

#### inbound_auth_username

Imported `sip` numbers: the inbound digest username. Passwords are never echoed.

#### inbound_allowed_addresses

Imported `sip` numbers: allowed source IPs/CIDRs.

#### termination_transport

Imported `sip` numbers: termination transport.

#### termination_auth_username

Imported `sip` numbers: the termination digest username. Passwords are never echoed.

#### termination_headers

Imported `sip` numbers: custom SIP headers added to every outbound INVITE through the termination.

#### whatsapp_phone_number_id

`whatsapp` numbers: the phone number id at Meta (the one in the Meta app’s WhatsApp settings). `null` for every other provider.

#### whatsapp_account_id

`whatsapp` numbers: id of the WhatsApp account (WABA connection) this number belongs to. `null` for every other provider.

#### whatsapp_settings

`whatsapp` numbers: the four switches, all keys always present (a key never set reads as its default: calling, messaging and typing indicator on, audio reply off). Change them with `PATCH /v1/agent/phone-numbers/{phone_number_id}`. `null` for every other provider.

#### sip_origination_uri

Imported `sip` numbers: point your trunk’s origination (inbound calls) at this address. `null` for other numbers.

## WhatsAppAccount Objects
    
    
    class WhatsAppAccount(APIModel)
    

#### waba_id

Id of the WhatsApp Business Account at Meta.

#### meta_app_id

Id of the Meta app the account was connected with.

#### display_name

The business’s verified name at Meta; empty if Meta has none.

#### status

`error` means the credentials stopped working (for example the access token was revoked); `status_detail` says why. Connecting another number of the same WABA with fresh credentials brings it back to `active`.

#### status_detail

Why the account is in `error`; empty otherwise.

#### webhook_callback_url

The callback URL to enter in your Meta app’s WhatsApp webhook settings. Empty (`""`) when this deployment has no public origin configured.

#### webhook_verify_token

The verify token to enter next to the callback URL in your Meta app’s webhook settings. Not a secret of the platform: it is the handshake value Meta sends back.

#### webhook_verified_at

When Meta’s webhook handshake last succeeded. `null` until you have entered the callback URL and verify token in Meta and Meta has verified them; calls cannot reach your agent before that.

#### phone_numbers

The account’s connected numbers, newest first.

#### WebhookPayload

The payload of a webhook. Compare `event` to find out which one it is.

# fishaudio.types.agents.params

What the methods of `client.agents` take: plain dicts.

## AgentAsrPatchParam Objects
    
    
    class AgentAsrPatchParam(TypedDict)
    

#### strict_language

Enforces voice.speaking_language whatever multilingual says: speech recognized as another language reaches the agent as [unintelligible speech]. Language is detected per utterance, so a short or heavily accented phrase in the speaking language can occasionally be detected as another language and replaced too. With deepgram:nova-3, speech in another language is usually not transcribed at all. Only enable it when you explicitly need to stop the agent from understanding other languages.

## AgentDisclosurePatchParam Objects
    
    
    class AgentDisclosurePatchParam(TypedDict)
    

#### mode

`off` (default): no notice. `text`: the agent says `text`. `audio`: the clip named by `audio_asset_id` is played.

#### text

With `mode` `text`, the words the agent says. With `mode` `audio`, what the clip says, which is what the transcript shows. Takes `{{variables}}` like `first_message`. Required when `mode` is `text` or `audio`. Up to 2,000 characters.

#### voice_id

`text` mode: the voice the notice is said in. A Voice Library voice or one of your clones by id, or one of the live3 speech model’s own voices by its lowercase name (clara, nora, owen, marco, milo, jonah, harper, patricia, maddie, ethan, tyler, brianna), whatever `voice.engine` is: the notice is then said in that voice’s Voice Library counterpart. `null` (default): the agent’s voice. An id your workspace cannot use is rejected with 422, as `voice.voice_id` is, when the notice starts to use it.

#### speed

`text` mode: speaking rate of the notice, 0.5 to 2.0. It takes the place of `voice.speed` for the notice, it does not multiply it. `null` (default): `voice.speed`.

#### audio_asset_id

`audio` mode: the id of a clip uploaded through `POST /v1/agent/disclosure-clips`. Required when `mode` is `audio`. If the clip is deleted, the agent says no notice until another clip is set.

## AgentPromptPatchParam Objects
    
    
    class AgentPromptPatchParam(TypedDict)
    

#### system_prompt

Limited to 64000 tokens (o200k_base), fewer on a model that lists a smaller `max_system_prompt_tokens` (`GET /v1/agent/llm-models`), 32000 on `realtime-1-mini` when `mode` is `realtime`; keeping it under 2000 tokens is recommended for latency and cost.

#### first_message_start

When the opener plays. `agent_first` (default): the agent speaks as soon as the call connects. `wait_for_caller`: the agent waits for the caller to speak first and plays the opener anyway once `first_message_max_wait_ms` has passed. `wait_for_caller` needs a `fixed` or `prompt` opener: with `first_message_mode` `off` the write is rejected with 422, and the stored values stay as they were. With a `fixed` opener the agent speaks after the caller does, or when the wait runs out; with a `prompt` opener it answers what the caller said first.

#### first_message_max_wait_ms

Milliseconds (1000-5000, default 3000) a `wait_for_caller` agent waits before it speaks anyway. Stored but has no effect while `first_message_start` is `agent_first`.

#### first_message_interruptible

Whether the caller can cut the opener off. `true`: interruptible. `false`: protected, the opener always plays to the end and what the caller says meanwhile is dropped, not answered afterwards. `null` or omitted (default): interruptible, the same as `true`. It does not follow `conversation.interruptible`. Reads always return `true` or `false`.

#### disclosure

A notice the agent says before its opening line on voice conversations, for example that the call is recorded or that the caller is talking to an AI. It is said word for word and cannot be interrupted: what the caller says over it is dropped and not answered afterwards. With `first_message_start` `wait_for_caller` it is said right before the opening line, once the wait is over. Text conversations do not send it. Patched field by field: a field left out keeps its value, and every field stays stored when `mode` changes.

## AgentBackgroundSoundParam Objects
    
    
    class AgentBackgroundSoundParam(TypedDict)
    

Write shape: replaces voice.background_sound as a whole (AgentVoicePatch null resets to the default). Strict, unlike the read model: a bad pairing 422s instead of silently falling back.

## AgentVoicePatchParam Objects
    
    
    class AgentVoicePatchParam(TypedDict)
    

#### voice_id

The agent’s voice: a Voice Library voice or one of your clones by id, or with engine live3 one of the speech model’s own voices by its lowercase name (clara, nora, owen, marco, milo, jonah, harper, patricia, and for the DT situation maddie, ethan, tyler, brianna). A name is rejected while the engine is fish_tts. When a session of an agent on one of the names runs on Fish TTS (a language other than English, or the speech model unavailable), it speaks a Voice Library counterpart of that voice. An id your workspace cannot use is rejected with 422 when it is set: one that is not in the Voice Library, is private to another workspace, was taken down, or is not a trained text-to-speech voice.

#### engine

Speech engine. live3 (the default for new agents) puts the Fish full-duplex speech model on the call: it listens while it speaks and takes turns on its own. It speaks English, and in a Voice Library voice or a clone also Japanese, Chinese, Korean, Spanish, French, German and Portuguese (ja, zh, ko, es, fr, de, pt). The speech model’s own voices are English: an agent on one of them runs sessions in another language on fish_tts, and so does every agent for a session in a language outside these eight. fish_tts speaks the model’s text through Fish TTS in the agent’s voice, and is what agents from before the engine existed run. While the engine is live3, speech recognition is managed automatically by the platform, and switching to live3 turns asr.multilingual on unless the same patch sets it. An agent still on the default voice also starts on the speech model’s voice Clara at the switch, unless it had one of the speech model’s voices before or the same patch picks a voice. An agent with a voice of its own keeps speaking it.

#### live3_prompt

live3 only. The situation the speech model speaks in: P2 (phone support), DT (drive-thru) or AIR (airline). Empty: the default. Ignored on fish_tts.

#### live3_fallback

live3 only. What happens to a session live3 cannot speak. fish_tts (default): the session runs on Fish TTS in the agent’s voice, and the session lists why in engine_fallbacks. none: no Fish TTS. What can be known before the call is refused with 422: publishing, making an older version live, or creating a session (web or outbound call, the console test call too), when the language is not one live3 speaks (en, ja, zh, ko, es, fr, de, pt), when one of the speech model’s own voices meets a language other than English, or when the agent’s voice is not a Voice Library voice or clone the team can use. A session’s overrides are checked the same way, once laid over the config. Draft saves are not checked. An inbound call’s conversation-init webhook voice override that live3 cannot run is left out, and the call runs on the agent’s own voice and language. A session live3 still cannot run (an inbound call, or a voice the engine refuses when the call starts) ends with conversation_status error and end_reason internal_error, and the session’s engine_refusal says why. Ignored on fish_tts.

#### effect

How the agent’s voice sounds on web calls (the console test call, the widget, the SDK). none (default): the clean voice. phone: a handset line, the 300 to 3400 Hz band with the codec’s grain. intercom: a small overdriven speaker, as at a drive-thru order post or a door intercom. Phone and WhatsApp calls already sound like a line and ignore it.

#### background_sound

A looping ambience the worker mixes under the agent’s voice. volume is the ambience’s gain relative to the agent’s voice, 0–1 (default 0.15). custom_asset_id names an uploaded clip (POST /agent/background-sounds) and is required with preset “custom”, refused otherwise. Replaces the whole object; null resets to off.

## AgentBackchannelPatchParam Objects
    
    
    class AgentBackchannelPatchParam(TypedDict)
    

#### enabled

Whether the agent backchannels. Default true. false turns them off: the agent may still add one now and then, and the first sound after the caller stops can come a little later.

#### strength

How readily the agent backchannels, a whole number from 1 (rarely) to 10 (at nearly every pause). null (default): the speech engine’s own setting, 6 on live3. Send null to go back to it. Not used while enabled is false.

## AgentReengageStepPatchParam Objects
    
    
    class AgentReengageStepPatchParam(TypedDict)
    

#### after_seconds

Seconds of silence, counted from the end of what the agent last said, before this follow-up, 3 to 600 seconds.

#### message

Text the agent says word for word as this follow-up, at most 500 characters. `{{variable}}` placeholders are filled in for each session. "" (default) lets the agent word the follow-up itself.

## AgentReengageSchedulePatchParam Objects
    
    
    class AgentReengageSchedulePatchParam(TypedDict)
    

Evenly spaced follow-ups, expanded into reengage.steps on write.

#### first_seconds

Seconds of silence, counted from the end of what the agent last said, before the first follow-up, 3 to 600 seconds.

#### interval_seconds

Seconds of silence after one follow-up before the next, 3 to 600 seconds.

#### count

How many follow-ups, 1 to 10.

#### messages

Texts the agent says word for word, one per follow-up in order, at most `count` items, each with the limits of a step’s message. With fewer items than `count` the last one repeats. Omit it and the agent words every follow-up itself.

## AgentReengagePatchParam Objects
    
    
    class AgentReengagePatchParam(TypedDict)
    

#### enabled

Whether the agent follows up when the caller stays silent (default false). `steps` sets when and what it says. Turning this off keeps the steps.

#### steps

The follow-ups the agent makes while the caller stays silent, in order, 1 to 10 steps. Used only while `enabled` is true. A new agent starts with two steps, after 8 and 10 seconds. When the caller speaks, the sequence starts over from the first step. Agents created before these settings existed keep their earlier behavior until changed: follow-ups after 5 and 10 seconds, then a hangup 10 seconds later. Replaces the whole list. Cannot be sent together with `schedule`.

#### exhausted_action

What happens when the last follow-up goes unanswered. `wait` (what a new agent starts with): the agent stays quiet until hangup_after_seconds ends the call. `hangup`: the agent hangs up after `exhausted_after_seconds` more seconds of silence. hangup_farewell_mode applies to either hangup. Agents created before this setting existed are on `hangup` until changed.

#### exhausted_after_seconds

Seconds of silence after the last follow-up before the agent hangs up, 3 to 600 seconds (default 10). Used only when `exhausted_action` is `hangup`.

#### schedule

Shorthand for evenly spaced follow-ups, accepted on writes only and never returned. It replaces `steps` with `count` steps (the first after `first_seconds`, each later one after `interval_seconds`) and sets `exhausted_after_seconds` to `interval_seconds` unless the same request sets it. `exhausted_action` stays as it is. Cannot be sent together with `steps`.

## AgentTransferPressKeysPatchParam Objects
    
    
    class AgentTransferPressKeysPatchParam(TypedDict)
    

#### enabled

When true, on the call to this destination the agent can press phone keys to get through the menu (`_press_keys`), and stay silent while the menu or a hold message plays (`_skip_turn`), before it briefs the person who answers. It works the same whether the caller’s own call is inbound or outbound, and does not depend on `tools.system_tools.press_keys`.

#### instructions

How to get through this number’s phone menu, written for the agent, such as `Press 2 for billing, then enter extension 204.` Optional, at most 500 characters. `{{variable}}` placeholders are filled in for each session. Without it the agent picks keys from the destination’s label and description and from what the caller asked for. Used only while enabled is true, and kept when it is false.

## AgentTransferDestinationPatchParam Objects
    
    
    class AgentTransferDestinationPatchParam(TypedDict)
    

#### phone_number

Destination in E.164, for type `phone`. Calls through a number bought on the platform can only be transferred to the supported countries. A number in another country is dialed by your own carrier, so it needs an imported SIP number: any imported number for a cold transfer, one with termination configured for a warm transfer. Without such a number in the team the write is rejected. On a call through any other number the destination is left out, and the agent cannot transfer to it.

#### sip_uri

Destination for type `sip`: the SIP address to transfer the call to, written `sip:user@host[:port][;transport=udp|tcp|tls]`, for example `sip:support@pbx.example.com`. The host must be a public domain name or IP address, and a `sips:` URI uses TLS. The URI holds only the address, in at most 512 characters: a password, headers or any other parameter is rejected, so use `auth_username` and `auth_password` for credentials and `headers` for SIP headers. Dynamic variables are not supported in the URI.

#### post_dial_digits

Keys pressed once the destination answers, to reach an extension behind a main number or to get through a fixed phone menu, such as `204` or `ww1w204#`. Optional, for `phone` and `sip` destinations. Allowed: `0-9`, `*`, `#`, `w` (a half-second pause) and `W` (a one-second pause), at most 32 of them. A custom dynamic variable such as `{{extension}}` is filled in for each session; system variables are not supported. The value as written, variables included, is at most 100 characters and holds at most 4 variables, each occurrence of a repeated variable counted. When a session has no usable value for it (missing, empty, or not keys once filled in), a transfer to this destination is refused on that session and the agent tells the caller; with `variables.on_missing` set to `reject`, a missing value refuses the session like any other variable. Pressed on warm transfers only: a cold transfer saves it but presses nothing. With `warm_human_detection` on, and always for `direct`, the transfer counts as answered only once a person speaks after the keys: see `warm_human_detection`. Do not put sensitive values in it, because it travels with the call setup. Empty or absent means no keys.

#### headers

SIP destinations only: custom SIP headers sent with the transferred call, as an object of header names and values, up to 20. A name starts with `X-` followed by letters, digits and hyphens, at most 64 characters in all, or is `User-to-User`. Names are not case-sensitive and `X-Fish-` names are reserved for headers the platform adds itself. A value is 1 to 1024 printable ASCII characters (128 for `User-to-User`) and can contain dynamic variables such as `{{customer_id}}`, filled in when the session starts. When a value cannot be filled in for a call, for example because a variable has no value and no default, the destination is left out of that call. A warm transfer sends the headers on the call the agent places to the destination. A cold transfer hands them to the caller’s carrier, which decides whether to pass them on.

#### warm_briefing_type

How `warm_briefing_instructions` is used. Applies to warm transfers whose warm_connect is `confirm` or `briefing`, and is ignored for cold transfers and `direct`. `prompt` (the default): the instructions guide the agent, which words the briefing itself and adds what it knows about the call. `fixed`: the instructions, with `{{variable}}` placeholders filled in, are exactly what the agent says to the person who answers, with nothing added. With `briefing`, the caller is connected once it is said. With `confirm`, the agent then waits for the person’s answer and can still tell them more about the call if they ask. When `warm_briefing_instructions` is empty, or only whitespace once placeholders are filled in, `fixed` works like `prompt`. With `warm_press_keys` on and `warm_human_detection` off, the agent first gets through the phone menu and says the instructions once a person answers.

#### warm_human_detection

Applies to warm transfers whose warm_connect is `confirm` or `briefing`, and is ignored for cold transfers and `direct`. When true, once the destination answers, the agent stays silent until the other side speaks, then classifies the pickup. A person is briefed as usual. Voicemail or an IVR (phone menu) ends the transfer as failed. A hold queue or silence keeps the agent waiting until `warm_confirm_timeout_seconds` ends the attempt as unreachable. With `post_dial_digits` set, the main number answers first, so the transfer counts as answered only once a person speaks after the keys: hold messages and ringing before that keep the agent silent and waiting. `warm_ring_timeout_seconds`, counted from the dial, bounds that wait and ends it as no answer; `warm_confirm_timeout_seconds` starts when the person speaks. A `direct` destination with `post_dial_digits` always waits this way, then joins the caller once the person has spoken and paused for 1.5 seconds without saying more. If the person keeps talking, the caller is joined about 3 seconds after the person is first heard, once what they said so far has been checked (up to about 3 seconds more). Voicemail or an IVR recognized while it waits fails the transfer instead. A failed transfer follows `on_failure`. Leave it off for destinations whose people are only reachable through a phone menu, because the menu stops the transfer.

#### warm_press_keys

Beta. Key presses on the call in which the agent reaches this destination, for a number that an automated phone menu answers before a person does. Applies to warm transfers whose warm_connect is `confirm` or `briefing`, and is ignored for cold transfers and `direct`. It has no effect while warm_human_detection is true, because that setting ends the transfer when a phone menu answers. With warm_briefing_type `fixed`, the agent gets through the menu first and says `warm_briefing_instructions` word for word once a person answers, unless that text is empty or only whitespace once placeholders are filled in, in which case it words the briefing itself as with `prompt`. The time spent in the menu counts toward `warm_confirm_timeout_seconds`, so such a destination usually needs a longer one. Absent means off. The list of destinations is replaced as a whole, so a destination sent without the field has it off.

#### warm_consult_uses_agent_settings

Compatibility option for warm transfers whose warm_connect is `confirm` or `briefing`, ignored for cold transfers and `direct`. Absent or true (recommended): on the call in which the agent briefs the destination, the agent uses the same turn-taking (response timing: `eagerness`, `response_wait_ms` and `response_max_wait_ms`), interruption (`interruption_sensitivity` and `interruption_ignore_phrases`) and language (`voice.speaking_language`) settings as on the call with the caller. False: that call keeps the older fixed behavior. Destinations that existed before this setting were set to false so their behavior did not change. Either way the destination can interrupt the agent on that call, whatever `interruptible` is set to, except while the agent says `warm_briefing_instructions` word for word under warm_briefing_type `fixed`; talking over that line does not stop it. A destination sent without the field keeps the value of the existing destination it replaces (same label, else a renamed one with the same phone number or SIP URI) and is true when it is new. Send true to switch a destination to the agent’s settings.

#### warm_connected_tone

Warm transfers only (all three `warm_connect` options), ignored for cold transfers. When true, the caller and the person at the destination both hear a built-in tone of about one second the moment the destination is connected into the caller’s call. Independent of `warm_connected_announcement_mode`: both can be on, and then the tone plays first and the announcement follows. Default false: no tone. Kept when the transfer is switched to cold, and has no effect there.

#### warm_connected_announcement_mode

Warm transfers only (all three `warm_connect` options), ignored for cold transfers. A line the agent says, in its own voice, to the caller and the person at the destination right after they are connected, played once and not interruptible, after which the agent leaves. Independent of `warm_connected_tone`: when both are on, the tone plays first and this line follows. `off` (default): no line. `generated`: the agent writes one short line in the caller’s language telling both sides who they are connected with and why, starting when the transfer starts; `warm_connected_announcement_instructions` can replace what the line says. `fixed`: the agent says `warm_connected_announcement_message` word for word. The line plays only once its voice is ready, and nothing replaces it: when they connect it is checked once, and with `warm_connected_tone` on it is checked again when the tone ends, so a line that becomes ready during the tone still follows it. Not ready by then (not yet written, or its voice failed): only the tone plays if `warm_connected_tone` is on, otherwise nothing plays. A value outside these three is rejected. Kept when the transfer is switched to cold, and has no effect there.

#### warm_connected_announcement_instructions

Used when `warm_connected_announcement_mode` is `generated`: optional instructions for what the line says, for example “Call them our billing team.” They replace the default instructions about what to say (who the caller is connected with, about what); the rules stay the same: one short sentence, in the caller’s language, no greeting or question. Empty (default) uses the default instructions. At most 500 characters (counted in UTF-16 code units; most emoji count as two), with surrounding whitespace removed. It can contain dynamic variables such as `{{team_name}}`, filled in when the session starts, and an unknown `{{system.*}}` variable is rejected. Stored apart from `warm_connected_announcement_message` and kept when the mode changes; no effect on cold transfers.

#### warm_connected_announcement_message

Used when `warm_connected_announcement_mode` is `fixed`: the line the agent says word for word to the caller and the destination when they are connected, at most 500 characters (counted in UTF-16 code units; most emoji count as two), with surrounding whitespace removed. It can contain dynamic variables such as `{{team_name}}`, filled in when the session starts, and an unknown `{{system.*}}` variable is rejected. A line that is empty once filled in plays nothing, as if the mode were `off`. Stored apart from `warm_connected_announcement_instructions` and kept when the mode changes; no effect on cold transfers.

#### auth_username

SIP destinations in `warm` mode only: the digest username the destination’s SIP server asks for. The agent places the call to a warm destination itself and answers the server’s 401 or 407 challenge with this username and the stored password. A response that carries it means a password is stored. A `cold` destination sent with it is rejected: a cold transfer hands the call to the caller’s carrier, which dials the destination and never has the credentials. Send null or an empty string to remove the credentials. A destination sent without the field keeps the credentials of the existing destination it replaces (same label, else a renamed one with the same SIP URI) while it stays a warm SIP destination on the same host and port, and loses them otherwise.

#### auth_password

Write-only digest password that goes with `auth_username`. It is stored encrypted and no response ever returns it. Omit it, or send an empty string, to keep the password already stored for a destination with the same SIP host and port and the same `auth_username`. It is required when the destination is new or its host, port or username changed. Sending the password that is already stored changes nothing. A new password takes effect on calls once the agent is published.

## AgentVoicemailDetectionPatchParam Objects
    
    
    class AgentVoicemailDetectionPatchParam(TypedDict)
    

#### enabled

Whether the agent detects voicemail on outbound phone calls. Default false.

#### action

What the agent does when the call reaches voicemail. `hang_up` (default) ends the call without leaving a message. `leave_message` waits for the greeting to finish, leaves a message and then ends the call. `message_mode` sets how the message is made.

#### message_mode

How the voicemail message is made. It only matters when `action` is `leave_message`. With `generated` the agent’s model writes a short message when the voicemail is recognized, and follows what the system prompt says to leave on a voicemail if it says anything. With `fixed` the agent says `message` word for word. A `fixed` mode with an empty `message` leaves a generated message. Omitted means `generated`, and a read leaves the field out at `generated`.

#### message

The message the agent says word for word in the `fixed` message_mode, at most 2000 characters. A `message` sent without `message_mode: "fixed"` is stored but not said. `{{variable}}` placeholders are filled in for each call. On a call where one of them has no value, or where the text is blank once they are filled in, the agent hangs up without leaving a message. Kept when `message_mode` is `generated` or `action` is `hang_up`. "" clears it, and an empty message is left out of what a read returns.

## AgentOutboundPatchParam Objects
    
    
    class AgentOutboundPatchParam(TypedDict)
    

#### voicemail_detection

Voicemail detection on outbound phone calls. When it is on and the call reaches a voicemail greeting, the agent does what `action` says. A call screener, a phone menu or a hold queue is not voicemail and does not trigger it. Inbound calls and web and API sessions ignore it. Fields you leave out keep their value.

## AgentEchoGuardPatchParam Objects
    
    
    class AgentEchoGuardPatchParam(TypedDict)
    

#### web_voice

Voice calls in a browser or app (web widget, SDK, test calls). Null uses the default (on).

#### phone_inbound

Inbound phone calls. Null uses the default (on).

#### phone_outbound

Outbound phone calls. Null uses the default (off).

## AgentTurnDetectorPatchParam Objects
    
    
    class AgentTurnDetectorPatchParam(TypedDict)
    

#### model

The model that judges the end of the caller’s turn. `fish` is Fish Audio’s turn detection model. It waits for the end of the caller’s thought, so a caller who pauses between two sentences or between groups of digits is less often answered in the middle. `legacy` is the earlier model. It answers sooner after a sentence that sounds complete. The default is `fish`. An account whose agents ran the earlier model before this setting existed has `legacy` as its default, so they behave as they did. An agent that never set the model reads the default, and a new agent is created with it.

## AgentConversationPatchParam Objects
    
    
    class AgentConversationPatchParam(TypedDict)
    

#### interruption_sensitivity

How much caller speech counts as an interruption while the agent speaks. With `low` the agent stops only for a firm, worded interjection and talks through background noise and short acknowledgements. `balanced` (default) interrupts on normal speech. With `high` the agent stops on the caller’s first word. With `immediate` the agent stops at the caller’s first sound, so backchannels such as “okay” and “yeah” stop it too, and it picks up where it stopped when the caller was only backchanneling or did not take the turn. `immediate` is only available to teams it has been enabled for, other teams get a 403 when they set it.

#### backchannel

The agent’s backchannels: a short “mm-hmm” or “okay” when the caller pauses. Applies to speech engines that backchannel, which is live3 today, and is ignored on the others. Fields you leave out keep their value.

#### reengage

Silence follow-ups: whether the agent speaks up while the caller stays silent, when, what it says, and what happens after the last follow-up. Fields you send replace the stored value, fields you leave out are kept.

#### hangup_farewell_mode

What the agent says before a silence hangup. `off` (default) hangs up without a word, `generated` says a short goodbye, `fixed` says hangup_farewell_message. A `fixed` mode with an empty message falls back to `generated`. If the caller speaks during the goodbye, the call goes on.

#### hangup_farewell_message

The goodbye said verbatim in the `fixed` hangup_farewell_mode, at most 500 characters. `{{variable}}` placeholders are filled in for each session. "" clears it.

#### echo_guard

Echo guard. For the first 3 seconds after the agent first starts talking in a call, the caller cannot interrupt it and anything the caller says while the agent is talking is not heard. This stops the agent’s own voice, echoing back from a speakerphone or laptop, from cutting it off. Per channel: true on, false off, null uses the default (on for web_voice and phone_inbound, off for phone_outbound). Channels you send replace the stored value, null on a channel resets it to the default, channels you leave out are kept. null resets every channel.

#### turn_detector

Turn detector: how the agent decides the caller has finished speaking, so it can answer. Applies to agents whose `voice.engine` is `fish_tts`. It has no effect when `asr.model` is a Fish realtime model (`fish_audio:transcribe-stream-1` or `fish_audio:transcribe-stream-2`), which detects the end of the turn itself. Fields you send replace the stored values, fields you leave out are kept. null on a field, or for the whole object, goes back to the default, which the response reports.

## PressKeysPatchParam Objects
    
    
    class PressKeysPatchParam(TypedDict)
    

#### enabled

When true, the agent gets two tools on outbound phone calls. `_press_keys` presses phone keys to get through an automated phone menu, and `_skip_turn` stays silent for a turn while a menu or a hold message plays. An agent test on the `phone_outbound` channel has them as well. Inbound calls and web and API sessions ignore it.

## SystemToolsPatchParam Objects
    
    
    class SystemToolsPatchParam(TypedDict)
    

#### press_keys

Beta. Key presses on outbound phone calls, for calls that reach an automated phone menu before a person. The fields sent are written, the others stay as they are.

## AgentToolsPatchParam Objects
    
    
    class AgentToolsPatchParam(TypedDict)
    

#### tool_ids

Replaces the attached tool set wholesale. Every id must be an existing tool in the agent’s workspace, else 422.

## ConversationInitWebhookParam Objects
    
    
    class ConversationInitWebhookParam(TypedDict)
    

#### secret

Optional HMAC-SHA256 signing secret (X-Fish-Webhook-Signature). Write-only: reads report `has_secret` instead of the value. Omit it (or send null) to keep the secret already stored for the same url; send an empty string to remove it.

#### keep_previous_secret_for_seconds

Secret rotation. When `secret` replaces the stored secret, the replaced one keeps signing as a second `v1` for this many seconds (at most 7 days), so your endpoint can switch without dropping a delivery. Omit it to switch at once. With the secret kept, 0 ends an open rotation window and any other value is ignored. Takes effect after the next publish.

#### timeout_seconds

How long the platform waits for the endpoint before connecting the call without its answer.

## PostCallWebhookParam Objects
    
    
    class PostCallWebhookParam(TypedDict)
    

#### secret

Optional HMAC-SHA256 signing secret (X-Fish-Webhook-Signature). Write-only: reads report `has_secret` instead of the value. Omit it (or send null) to keep the secret already stored for the same url; send an empty string to remove it.

#### keep_previous_secret_for_seconds

Secret rotation. When `secret` replaces the stored secret, the replaced one keeps signing as a second `v1` for this many seconds (at most 7 days), so your endpoint can switch without dropping a delivery. Omit it to switch at once. With the secret kept, 0 ends an open rotation window and any other value is ignored. Takes effect after the next publish.

## AgentWebhooksPatchParam Objects
    
    
    class AgentWebhooksPatchParam(TypedDict)
    

#### conversation_init

Pre-call webhook for inbound phone calls: called while the call is being set up. The response’s `dynamic_variables` render into the published prompt before the agent speaks. It can also carry `overrides`, `end_user_id`, `metadata` and `llm_extra_body`, same names and shapes as on `POST /v1/agent/sessions`, as an API key with every scope would send them. A field the call cannot use is left out and the call still connects. An override is left out a section at a time (`voice`, `prompt`, …). On a live3 agent with `voice.live3_fallback` `none`, that includes a `voice` override live3 cannot run: the call runs on the agent’s own language and voice. The session detail’s `init_webhook_ignored` lists what was left out and why. An explicit null removes the webhook. Takes effect after the next publish.

#### post_call

Up to 5 endpoints, each receiving every post-call event. Replaces the configured list wholesale; a single object is still accepted and is stored as a one-element list, and null (or an empty list) clears every endpoint. URLs must be unique.

## AgentKnowledgeBasePatchParam Objects
    
    
    class AgentKnowledgeBasePatchParam(TypedDict)
    

#### enabled

Whether the agent retrieves from its attached sources. Defaults to true when omitted alongside a non-empty knowledge_source_ids; send false explicitly to attach sources without using them yet.

#### knowledge_source_ids

Replaces the attached knowledge sources wholesale. Every id must be an existing knowledge source visible to the agent, else 422: a workspace knowledge source, or this agent’s own private one. Another agent’s private knowledge source is refused. Leaving a private id out only unmounts it from the draft; it is not deleted. To delete it, use `DELETE /v1/agent/knowledge-sources/{source_id}`. The read-only knowledge_sources field returned by GET is not accepted here: remove it before sending a GET knowledge_base back.

## AgentLLMCustomConfigParam Objects
    
    
    class AgentLLMCustomConfigParam(TypedDict)
    

#### api_key

Sent to your endpoint as the Authorization bearer token; write-only, reads return null. Required when introducing `custom`; omit to keep the stored key when updating.

#### headers

Extra headers sent on every request to your endpoint, such as `x-vercel-protection-bypass`. Reads return the stored map. Omit to keep the stored headers, `{}` clears them.

#### response_timeout_ms

Milliseconds each request waits for your endpoint to start its response (the response headers, not the first token), 1000 to 60000. Past it the request fails as a `timeout` and is sent once more; once the response has started nothing limits it. Default 10000 (10 seconds). Omit to keep the stored value; send 10000 to go back to the default. With `llm.fallback.mode` `manual` the endpoint’s `llm.fallback.primary.ttft_timeout_ms` applies instead.

## AgentLLMParallelParam Objects
    
    
    class AgentLLMParallelParam(TypedDict)
    

#### kick_in_ms

The agent’s own model keeps the reply if its first token comes within this many milliseconds; past it, this fallback’s reply is used. The other request is cancelled.

## AgentLLMFallbackModelParam Objects
    
    
    class AgentLLMFallbackModelParam(TypedDict)
    

#### custom

A customer endpoint, with the same rules as `llm.custom`. Omit `api_key` to keep the stored key of the fallback with the same `base_url` and `model`.

#### ttft_timeout_ms

Milliseconds the model gets to start its reply (first text or tool call). Past it, the reply moves to the next fallback model. Not set: defaults to 5000 ms (5 seconds).

#### total_timeout_ms

Milliseconds the model gets to finish its reply. Past it, a reply nothing of which was spoken yet moves to the next fallback model; one already being spoken fails like any failed reply. At least `ttft_timeout_ms` when both are set. Not set: no limit.

#### parallel

First entry only: request this model together with the agent’s own model. Both requests bill their tokens.

## AgentLLMTimeoutsParam Objects
    
    
    class AgentLLMTimeoutsParam(TypedDict)
    

The agent’s own model’s timeouts, write model. Unset ttft_timeout_ms = 5000 ms (5 seconds); unset total_timeout_ms = no limit. The two are compared only when both are set.

#### ttft_timeout_ms

Milliseconds the model gets to start its reply (first text or tool call). Past it, the reply moves to the next fallback model. Not set: defaults to 5000 ms (5 seconds).

#### total_timeout_ms

Milliseconds the model gets to finish its reply. Past it, a reply nothing of which was spoken yet moves to the next fallback model; one already being spoken fails like any failed reply. At least `ttft_timeout_ms` when both are set. Not set: no limit.

## AgentLLMFallbackParam Objects
    
    
    class AgentLLMFallbackParam(TypedDict)
    

#### models

Fallback models in order, 1 to 3. Only with mode `manual`.

#### primary

The agent’s own model’s timeouts. Only with mode `manual`.

## AgentLLMPatchParam Objects
    
    
    class AgentLLMPatchParam(TypedDict)
    

#### custom

Your own OpenAI-compatible endpoint; mutually exclusive with `model`, explicit null reverts to the platform model. It has no fallback by default: if it keeps failing, the call ends. To have other models answer, set `fallback` to mode `manual` with `models`.

#### fallback

What the agent tries after its model fails. `platform` (default): the platform’s built-in fallback for platform models, none for `custom`. `manual`: `models` in order. `off`: no other model. Replaces the whole fallback; null means `platform`.

## AgentConfigPatchParam Objects
    
    
    class AgentConfigPatchParam(TypedDict)
    

#### mode

What runs the agent’s voice calls. pipeline, the default, chains the agent’s speech recognition (asr), language model (llm) and speech model (voice.engine). realtime puts Fish Audio’s realtime voice model, realtime-1-mini, on the call. One model listens, takes turns, writes the replies and speaks them in the agent’s voice (voice.voice_id), with the agent’s prompt and tools. Under realtime the agent keeps its llm, asr, voice.engine, voice.tts_model and turn-taking settings. They do not act on a realtime call and run the agent’s text conversations, its tests and the calls the realtime model does not take. It runs sessions in every language. A call it cannot take runs as pipeline with the agent’s text-to-speech model. Knowledge base documents are not used on realtime calls.

#### variables

Default values for the {{placeholders}} in the configured text, used when the session supplies none (the map replaces as a whole), and on_missing for a placeholder with neither: keep leaves it as written (default), empty renders it as empty text, reject refuses the session.

## AgentCreateTemplateParam Objects
    
    
    class AgentCreateTemplateParam(TypedDict)
    

The template to start a new agent from. The server lays the template’s config for one conversation language under the request’s `config`, and records the template on the agent.

#### key

Key of a published template, as `GET /v1/agent/templates` lists it. An unknown or unpublished key is a 422.

#### version

The template version you read. Optional. Only the latest version is supported for now: when sent it must equal the template’s current version, else 409 with the current version in the message. Reading and creating from an earlier version will be supported later.

#### language

The conversation language whose content of the template is used. Default `"en"`. A language the template has no content in is a 422 that lists the ones it has.

#### fields

Values for the fields the template declares (`GET /v1/agent/templates/{key}` lists them), by field key. A key the template does not declare is a 422, and so is a required field that is missing or only whitespace. Each value is written into `config.variables.defaults` under its key, over the default of the same name; an optional field left out is written as an empty string, so its `{{placeholder}}` renders as empty text.

## AgentImageAvatarParam Objects
    
    
    class AgentImageAvatarParam(TypedDict)
    

#### url

HTTPS image URL displayed in place of the default avatar (`https://` only, no embedded credentials or whitespace, up to 2,048 characters).

## AgentIntegrationPreToolSpeechParam Objects
    
    
    class AgentIntegrationPreToolSpeechParam(TypedDict)
    

An integration attachment’s setting, the same shape as a tool’s so both can grow the same options. No `static`: there is no line to say.

## AgentOrbAvatarParam Objects
    
    
    class AgentOrbAvatarParam(TypedDict)
    

#### color_1

Primary orb gradient color as a 6-digit hex value (e.g. `7cc4ff`).

#### color_2

Secondary orb gradient color as a 6-digit hex value (e.g. `0a3f8f`).

## AgentSessionContextParam Objects
    
    
    class AgentSessionContextParam(TypedDict)
    

Per-session overrides of the agent’s context switches (the config’s `context` section). A switch left out follows the agent.

#### current_time

Whether the agent knows the current date and time in this session. Omit it to follow the agent’s `context.current_time`. `false` withholds both from this session, `true` injects them even when the agent has them off.

## AgentSessionToolsOverridesParam Objects
    
    
    class AgentSessionToolsOverridesParam(TypedDict)
    

The tools section of a session’s overrides: the built-in tools only.

## AgentSessionOverridesParam Objects
    
    
    class AgentSessionOverridesParam(TypedDict)
    

The agent config this session runs instead of the published one, with the shape and rules of `PATCH /v1/agent/agents/{agent_id}/config`: each section sent is laid over the published config, a field left out keeps the agent’s value. The flat fields from before (`system_prompt`, `first_message*`, `voice_id`, `language`) are deprecated aliases of their `prompt` and `voice` paths. A section and an alias of it in one request is a 422.

#### prompt

Replaces prompt fields for this session. Sending only `first_message` speaks it as a fixed opener and only `first_message_prompt` generates the opener, unless `first_message_mode` says otherwise. Both without a mode is a 422.

#### first_message

Deprecated: use `prompt.first_message`.

#### first_message_prompt

Deprecated: use `prompt.first_message_prompt`.

#### first_message_start

Deprecated: use `prompt.first_message_start`.

#### first_message_max_wait_ms

Deprecated: use `prompt.first_message_max_wait_ms`.

#### first_message_interruptible

Deprecated: use `prompt.first_message_interruptible`.

#### system_prompt

Deprecated: use `prompt.system_prompt`.

#### voice_id

Deprecated: use `voice.voice_id`.

#### language

Deprecated: use `voice.speaking_language`.

#### conversation

`keypad_menu` applies to inbound calls, `outbound` to outbound calls and `transfer_destinations` to phone calls.

## AgentTestJudgeParam Objects
    
    
    class AgentTestJudgeParam(TypedDict)
    

The model that judges a `next_reply` or `simulation` test, and how much it reasons before its verdict.

#### model

One of the models `GET /v1/agent/llm-models` lists with `test_judge`.

#### reasoning_level

One of the levels `test_judge.reasoning_levels` lists for the model. Null reasons at the model’s default level.

## AgentTestReferencedToolParam Objects
    
    
    class AgentTestReferencedToolParam(TypedDict)
    

Tool the runner should (or should not) observe on the next turn. A webhook or client tool is referenced by its library id, an integration tool by “<provider_key>:<tool_name>” (for example “google_calendar:create_event”), a system tool by its tool name (for example “_end_call”). `name` may be left out for a system tool.

## AgentTestSuccessConditionParam Objects
    
    
    class AgentTestSuccessConditionParam(TypedDict)
    

One natural-language criterion the judge scores on the whole conversation.

## AgentTestParamMatcherParam Objects
    
    
    class AgentTestParamMatcherParam(TypedDict)
    

How one tool argument is compared: exact string equality, a regular expression searched in the value, or mere presence. Regexes are JavaScript without flags, mock conditions run in the runtime as written and assertions are translated to Python for scoring.

## AgentTestToolCallAssertionParam Objects
    
    
    class AgentTestToolCallAssertionParam(TypedDict)
    

The agent must have called this tool, optionally with matching arguments, between min_calls and max_calls times (calls that match).

## AgentTestSimulationAssertionsParam Objects
    
    
    class AgentTestSimulationAssertionsParam(TypedDict)
    

Deterministic checks run before the judge, no LLM involved.

## AgentTestToolMockParam Objects
    
    
    class AgentTestToolMockParam(TypedDict)
    

A canned result for one library or integration tool, optionally gated on the call arguments. A system tool takes no mock.

## AgentTestToolMocksParam Objects
    
    
    class AgentTestToolMocksParam(TypedDict)
    

all: every tool answers from a mock, except real_tools, which run for real. selected: only the listed tools do, the rest follow fallback. none: every tool hits its real endpoint.

## AgentTestSimulationContextParam Objects
    
    
    class AgentTestSimulationContextParam(TypedDict)
    

The run’s platform context switches, the agent config’s `context` section for a test. Off so a date pinned in the prompt holds.

## AgentToolPreToolSpeechParam Objects
    
    
    class AgentToolPreToolSpeechParam(TypedDict)
    

#### message

What to say. Required, and only used, when `mode` is `static`.

## CallingWindowParam Objects
    
    
    class CallingWindowParam(TypedDict)
    

Some weekdays, from `start` up to `end` on the local clock.

#### end

Later than `start` on the same day. 24:00 is midnight.

## CallingHoursParam Objects
    
    
    class CallingHoursParam(TypedDict)
    

#### timezone

The campaign’s time zone, an IANA name.

#### contact_timezone

Which clock each contact’s calling hours are read on. `infer`: the contact’s own `timezone`, else the zones its number can be in, else the campaign’s. `provided`: the contact’s own `timezone`, else the campaign’s. `campaign`: the campaign’s for everyone.

#### excluded_dates

Dates no call is placed on, each written YYYY-MM-DD and read on the same clock as the windows.

## CampaignContactInputParam Objects
    
    
    class CampaignContactInputParam(TypedDict)
    

One contact to add. A row that cannot be called is left out and named in `rejected`, so `timezone` and `start_at` are checked row by row.

#### to_number

The number to call, in E.164. Spaces, brackets, dots and dashes in it are dropped.

#### metadata

Returned as is on the session of each call to this contact.

#### timezone

The contact’s time zone, an IANA name.

#### start_at

The contact’s earliest call, with an offset or Z.

## CampaignOutcomeInputParam Objects
    
    
    class CampaignOutcomeInputParam(TypedDict)
    

#### id

Given by the server. Sent back, it keeps the outcome and the contacts counted under it. An outcome sent without an id of this campaign is a new one.

#### name

Up to 40 characters, different for each outcome of the campaign.

#### prompt

When a call counts for this outcome, in your own words, in up to 500 characters. Empty: the outcome is read from its name.

## CampaignFunnelInputParam Objects
    
    
    class CampaignFunnelInputParam(TypedDict)
    

#### steps

One to three steps a contact goes through, first step first. A contact at a later step counts for the earlier ones too.

## CampaignOutcomesInputParam Objects
    
    
    class CampaignOutcomesInputParam(TypedDict)
    

What a call of the campaign can end with. Each call a person answered is sorted into one of them, or into none. It changes nothing about the calls, and may change in every status.

#### funnels

Up to three, the most important first: a call that fits steps of two funnels counts for the one listed first.

#### others

Up to ten outcomes that are no step of a funnel.

## CampaignRetryParam Objects
    
    
    class CampaignRetryParam(TypedDict)
    

#### after_seconds

Seconds after the call before it ended.

## ToolHeaderInputParam Objects
    
    
    class ToolHeaderInputParam(TypedDict)
    

A header on the PATCH request: same as the create payload except that `value` may be null.

#### value

Header value, always present. A string sets the value (up to 4000 characters, may contain `{{variables}}`); an empty string clears it; null keeps the value already stored for the header with the same name (case-insensitive) and kind, so a header read back from Get Tool with `value: null` can be sent back unchanged. null is accepted only for write-only headers: the credential kinds (authorization_bearer / authorization_basic) and custom headers whose name looks like a credential (containing auth, token, secret, password, cookie, signature, credential, bearer, jwt, api-key or a standalone key). Returns 422 when null is sent for any other header, when the same name appears twice alongside a null, or when no stored header has that name and kind.

## WhatsAppSettingsParam Objects
    
    
    class WhatsAppSettingsParam(TypedDict)
    

Partial update of a WhatsApp number’s switches: a key you send changes, a key you omit (or send as `null`) keeps its value.

#### calling_enabled

Turn calling on or off. Also applied at Meta, so it can fail with 502, and returns 409 while the WhatsApp account is not `active`.

#### messaging_enabled

Turn text-message replies on or off.

#### audio_reply_enabled

Reply with voice notes (`true`) or text (`false`).

#### typing_indicator_enabled

Show or hide the typing indicator.

#### AgentSessionAsrOverridesParam

Deprecated: use `AgentAsrPatchParam`.

#### AgentLLMCustomParam

Deprecated: use `AgentLLMCustomConfigParam`.

#### AgentLLMFallbackModelPayloadParam

Deprecated: use `AgentLLMFallbackModelParam`.

#### AgentLLMFallbackPayloadParam

Deprecated: use `AgentLLMFallbackParam`.

#### AgentSessionLlmOverridesParam

Deprecated: use `AgentLLMPatchParam`.

# fishaudio.types.agents

Types of `client.agents`.

# fishaudio.types.duplex

Types for the Duplex API Converse (`/v1/duplex/converse`). The settings are sent in `session.start`; the events are what the server sends. Field names are the wire names.

## DuplexAudioConfig Objects
    
    
    class DuplexAudioConfig(_Settings)
    

The caller’s audio, and the agent’s. **Attributes** :

  * `encoding` \- “pcm_s16le” (16-bit signed little-endian mono) or “mulaw” (8-bit G.711, at 8000 Hz only)
  * `sample_rate` \- Sample rate of the caller’s audio, in Hz
  * `output_sample_rate` \- Sample rate of the agent’s PCM audio. By default the server uses `sample_rate`
  * `noise_cancellation` \- Ask the server to denoise the caller’s audio. `session.started` says whether it is on. Server default: False



## DuplexVoice Objects
    
    
    class DuplexVoice(_Settings)
    

The agent’s voice. **Attributes** :

  * `reference_id` \- A Fish Voice Library model ID, 1 to 128 characters



## DuplexTurns Objects
    
    
    class DuplexTurns(_Settings)
    

Turn detection and transcription. The server defaults each flag to False except `transcription`, which defaults to True. In audio-only mode, `audio_start_ms` and `audio_end_ms` measure milliseconds from the first input sample. They include every audio frame the SDK sends, including any silence it adds. To slice your own audio, pass `silence_fill=False` to `converse` and send any silence yourself: your code never sees the silence the SDK adds. **Attributes** :

  * `eager` \- `turn.eager` and `turn.resumed`, to start your reply during the caller’s pause
  * `backchannel` \- `turn.backchannel` when the caller says “mm-hm” while the agent speaks
  * `interim` \- `turn.interim` drafts of the caller’s words, for captions
  * `speech_started` \- `turn.speech_started` and `turn.speech_ended`
  * `transcription` \- Set to False for audio-only turn detection
  * `eagerness` \- Only with `transcription=False`: with transcription on, the server refuses the session (`invalid_session_start`). “low” waits longer than “default” before ending a turn



## DuplexBackchannel Objects
    
    
    class DuplexBackchannel(_Settings)
    

The agent’s own backchannels. **Attributes** :

  * `strength` \- How readily the agent backchannels, 1 to 10



## DuplexPlayback Objects
    
    
    class DuplexPlayback(_Settings)
    

Your playback, so that `heard_text` matches what the caller heard. **Attributes** :

  * `delay_ms` \- Latency of your speaker or jitter buffer, 0 to 2000 ms. Server default: 0



## DuplexLimits Objects
    
    
    class DuplexLimits(_Received)
    

The session’s limits. A limit the server leaves out is None.

## DuplexTextRules Objects
    
    
    class DuplexTextRules(_Received)
    

How the reply text you send should be written. **Attributes** :

  * `numbers` \- “spoken” (as words) or “written”
  * `ack_in_t` \- Whether a reply may open with an acknowledgement such as “Sure”
  * `avoid` \- Punctuation forms to avoid, such as “colon”



## DuplexStartedAudio Objects
    
    
    class DuplexStartedAudio(_Received)
    

The audio format of the session, as the server took it.

## DuplexNoiseCancellation Objects
    
    
    class DuplexNoiseCancellation(_Received)
    

Whether the caller’s audio is denoised, and the listening delay it adds.

## DuplexAgentSnapshot Objects
    
    
    class DuplexAgentSnapshot(_Received)
    

The agent’s reply at the time of the event. **Attributes** :

  * `reply_id` \- The reply, or None when there is none
  * `state` \- “idle”, “pending”, “speaking”, “interrupted”, “completed”, “partial” or “failed”
  * `heard_text` \- What the caller has heard of it
  * `basis` \- “aligned” or “estimated”



## DuplexSessionStartedEvent Objects
    
    
    class DuplexSessionStartedEvent(_Event)
    

The session is live: the first event. The SDK starts sending your audio now. **Attributes** :

  * `session_id` \- The session’s ID
  * `limits` \- Message, text and time limits
  * `text_rules` \- How to write the reply text, for your LLM prompt
  * `audio` \- The audio format in effect; play the agent’s audio at `audio.output_sample_rate`
  * `noise_cancellation` \- Whether denoising is on



## DuplexAudioEvent Objects
    
    
    class DuplexAudioEvent(_Event)
    

The agent’s audio: PCM s16le mono at the output sample rate, silence included.

## DuplexTurnEagerEvent Objects
    
    
    class DuplexTurnEagerEvent(_Event)
    

The caller paused and may be done. Start your reply with `for_=eager_id`. **Attributes** :

  * `text` \- The caller’s words; None when transcription is off
  * `audio_start_ms` \- Where the turn starts in the caller audio sent, in ms (see `DuplexTurns`); None when transcription is on
  * `audio_end_ms` \- Where it ends, from the same start; None when transcription is on



## DuplexTurnResumedEvent Objects
    
    
    class DuplexTurnResumedEvent(_Event)
    

The caller went on speaking: the eager turn will not be committed.

## DuplexTurnCommittedEvent Objects
    
    
    class DuplexTurnCommittedEvent(_Event)
    

The caller’s turn is final. **Attributes** :

  * `text` \- The caller’s words; None when transcription is off
  * `audio_start_ms` \- Where the turn starts in the caller audio sent, in ms (see `DuplexTurns`); None when transcription is on
  * `audio_end_ms` \- Where it ends, from the same start; None when transcription is on
  * `kind` \- “turn”, or “aside” (it should not cancel a committed reply)
  * `approved_eager_id` \- The eager turn this commits, if any: a reply sent for it is released
  * `lead_ms` \- How much earlier the eager reply could start



## DuplexTurnDroppedEvent Objects
    
    
    class DuplexTurnDroppedEvent(_Event)
    

Sound that was not a turn of the caller’s. **Attributes** :

  * `reason` \- “nonuser”, “filler”, “backchannel”, “echo”, “no_commit” or “asr_lost”



## DuplexTurnBackchannelEvent Objects
    
    
    class DuplexTurnBackchannelEvent(_Event)
    

The caller acknowledged the agent (“mm-hm”) while it spoke. **Attributes** :

  * `text` \- The caller’s words; None when transcription is off



## DuplexTurnInterimEvent Objects
    
    
    class DuplexTurnInterimEvent(_Event)
    

A draft of the caller’s words, for captions.

## DuplexTurnSpeechStartedEvent Objects
    
    
    class DuplexTurnSpeechStartedEvent(_Event)
    

The server began tracking a caller sound (not necessarily a turn). **Attributes** :

  * `at_ms` \- When, on the session’s output clock
  * `audio_start_ms` \- Where the sound starts in the caller audio sent, in ms (see `DuplexTurns`); None when transcription is on



## DuplexTurnSpeechEndedEvent Objects
    
    
    class DuplexTurnSpeechEndedEvent(_Event)
    

The caller sound has ended.

## DuplexReplyStartedEvent Objects
    
    
    class DuplexReplyStartedEvent(_Event)
    

The agent started speaking a reply.

## DuplexReplyProgressEvent Objects
    
    
    class DuplexReplyProgressEvent(_Event)
    

How much of a reply has been spoken. **Attributes** :

  * `basis` \- “aligned” or “estimated”



## DuplexReplyInterruptedEvent Objects
    
    
    class DuplexReplyInterruptedEvent(_Event)
    

A reply stopped before its end. Stop playing its queued audio. **Attributes** :

  * `by` \- “caller”, “client” or “replaced”



## DuplexReplyDoneEvent Objects
    
    
    class DuplexReplyDoneEvent(_Event)
    

The last event of every reply. Put `heard_text` in your conversation history, never `unheard_text`. **Attributes** :

  * `status` \- “completed”, “interrupted”, “partial”, “replaced”, “rejected” or “failed”
  * `heard_text` \- What the caller heard
  * `unheard_text` \- What was not played



## DuplexAgentSpeechEvent Objects
    
    
    class DuplexAgentSpeechEvent(_Event)
    

The agent made a sound of its own. **Attributes** :

  * `kind` \- “backchannel” or “own”



## DuplexSessionEndingEvent Objects
    
    
    class DuplexSessionEndingEvent(_Event)
    

The session reaches its time limit in `in_s` seconds.

## DuplexErrorEvent Objects
    
    
    class DuplexErrorEvent(_Event)
    

An error the session survives (`recoverable` True). An error that ends the session is raised as `DuplexError` instead.

## DuplexUnknownEvent Objects
    
    
    class DuplexUnknownEvent(BaseModel)
    

An event of a type this SDK version does not know. `type` is always “unknown”, so checking `event.type` still narrows the known events; the wire type is in `wire_type` and the whole decoded message in `raw`. When a later version types the event, it stops arriving as unknown, so give your event handling a default branch.

#### DuplexEvent

Any event of a Duplex session; tell them apart by `type`.

# fishaudio.types.shared

Shared types used across the SDK.

## PaginatedResponse Objects
    
    
    class PaginatedResponse(BaseModel, Generic[T])
    

One page of a list, such as `voices.list()`. The paging fields after `items` are None when the response does not include them. **Attributes** :

  * `total` \- The number of items in this result, only when `total_is_exact` is True (a title search of the public library sorted by `"score"` keeps at most its 200 best matches, and counts those). Otherwise it is a paging hint, not a count: when you browse the public voice library, or search it sorted by `"task_count"`, it stops at about 1,000 (for example 1020 with `page_size=30`), however many voices match.
  * `items` \- The items of this page
  * `has_more` \- Whether you can request the next page. False on the last page you can reach, even when more items match (see `window_limited`). Use it, not `total`, to stop paging: go on only while it is True. None when the response does not say.
  * `total_is_exact` \- True when `total` is the exact number of items in this result.
  * `window_limited` \- True when items of this result lie past the window that paging can reach (see `max_offset`), or when this page starts at or past `max_offset`. To reach them, narrow the query, for example with `title`.
  * `max_offset` \- A page must start before this zero-based item offset; a page that starts at or past it has no items. None when the list sets no such limit.
  * `accessible_upper_bound` \- The most items you can reach by paging with this page size. None when the list sets no such limit.



#### warn_if_deprecated_model
    
    
    def warn_if_deprecated_model(
            model: Optional[str],
            deprecated: Mapping[str, str] = DEPRECATED_TTS_MODELS) -> None
    

Emit a FutureWarning if `model` is a key of `deprecated`. `deprecated` maps the deprecated models of one API to their messages: DEPRECATED_TTS_MODELS (the default) or DEPRECATED_ASR_MODELS. FutureWarning, unlike DeprecationWarning, is shown by default in any module, so applications that call the SDK see it. The warning is attributed to the line that called the SDK method (for an async method, the line that awaited it), so Python’s warning filters decide how often it is shown: by default once per such line, so a loop does not repeat it. A coroutine scheduled with asyncio.create_task or gather runs from asyncio’s own code, so its warning is attributed there and shown once in all.

#### warn_if_no_asr_model
    
    
    def warn_if_no_asr_model(model: Optional[str]) -> None
    

Emit a FutureWarning when a transcription is sent without a model. `model` is the value the request sends; None or an empty string means none, and the API then runs the request on its default model. Attributed to the line that called the SDK method, as warn_if_deprecated_model is, so Python’s warning filters decide how often it is shown: by default once per such line; under an “error” filter it raises on every call, before the request is sent.

# fishaudio.types.auth

Types of `client.auth`.

## EphemeralToken Objects
    
    
    class EphemeralToken(APIModel)
    

A one-time `ek-fish-` token, minted for a browser, mobile or desktop client to connect to Fish Audio directly. The token is shown masked when the object is printed or logged; the `token` attribute holds the value to hand to the client. **Attributes** :

  * `token` \- The token (`ek-fish-...`). The API returns it once
  * `token_id` \- Identifier of the token (`etk_...`), not secret
  * `expires_at` \- When the token can no longer be redeemed (UTC, ISO 8601)
  * `expires_in` \- Seconds from minting until `expires_at`
  * `scopes` \- The scopes the token carries
  * `single_use` \- Whether the token is used up by its first request or connection
  * `max_session_duration_seconds` \- How long a WebSocket session on the token can last



#### headers
    
    
    @property
    def headers() -> httpx.Headers
    

Headers of the HTTP response. Empty on a model that was created without a response.

# fishaudio.types.voices

Voice and model management types.

## Sample Objects
    
    
    class Sample(BaseModel)
    

A sample audio for a voice model. **Attributes** :

  * `title` \- Title/name of the audio sample
  * `text` \- Transcription of the spoken content in the sample
  * `task_id` \- Unique identifier for the sample task
  * `audio` \- URL or path to the audio file



## Author Objects
    
    
    class Author(BaseModel)
    

Voice model author information. **Attributes** :

  * `id` \- Unique author identifier
  * `nickname` \- Author’s display name
  * `avatar` \- URL to author’s avatar image



## Voice Objects
    
    
    class Voice(BaseModel)
    

A voice model. Represents a TTS voice that can be used for synthesis. **Attributes** :

  * `id` \- Unique voice model identifier (use as reference_id in TTS)
  * `type` \- Model type. Options: “svc” (singing voice conversion), “tts” (text-to-speech)
  * `title` \- Voice model title/name
  * `description` \- Detailed description of the voice model
  * `cover_image` \- URL to the voice model’s cover image
  * `train_mode` \- Training mode used. Options: “fast”, “full”
  * `state` \- Current model state. Options: “created”, “training”, “trained”, “failed”
  * `tags` \- List of tags for categorization (e.g., [“male”, “english”, “young”])
  * `samples` \- List of audio samples demonstrating the voice
  * `created_at` \- Timestamp when the model was created
  * `updated_at` \- Timestamp when the model was last updated
  * `languages` \- List of supported language codes (e.g., [“en”, “zh”])
  * `visibility` \- Model visibility. Options: “public”, “private”, “unlist”
  * `lock_visibility` \- Whether visibility setting is locked
  * `like_count` \- Number of likes the model has received
  * `mark_count` \- Number of bookmarks/favorites
  * `shared_count` \- Number of times the model has been shared
  * `task_count` \- Number of times the model has been used for generation
  * `liked` \- Whether the current user has liked this model. Default: False
  * `marked` \- Whether the current user has bookmarked this model. Default: False
  * `author` \- Information about the voice model’s creator



# fishaudio.types.asr_realtime

Types for realtime speech-to-text (`/v1/asr/realtime`).

## ASRTurnDetection Objects
    
    
    class ASRTurnDetection(BaseModel)
    

How the server decides that a turn has ended. Fields left as None are not sent: the server uses its default at session start, and keeps the current value in a mid-session `configure`. **Attributes** :

  * `mode` \- “auto” (default): the server judges when the user has finished and tells user turns from noise and other voices. “vad”: a turn ends after silence_timeout_ms of silence. “manual”: a turn ends when you send finalize
  * `eager` \- Send eager_end_of_turn events (auto mode only). Server default: False
  * `silence_timeout_ms` \- Silence that ends a turn. auto: default 5000, allowed 3000-60000. vad: default 700, allowed 300-60000. manual: default 60000, allowed 300-60000



## ASRResults Objects
    
    
    class ASRResults(BaseModel)
    

Which results the server sends, and what the transcript text contains. Fields left as None are not sent: the server uses its default at session start, and keeps the current value in a mid-session `configure`. **Attributes** :

  * `drafts` \- Send live draft events. Server default: False
  * `ignore_timestamps` \- False adds word timings to committed events. Server default: True
  * `diarize` \- Speaker tags such as `<|speaker:0|>` in the text. Server default: True
  * `tag_audio_events` \- Sound tags such as `[laughter]` in the text. Server default: True
  * `speaker_turns` \- True adds a speaker_turns list to draft, eager_end_of_turn and committed events: one entry per speaker tag in the text, in order. The server includes the list only when diarize is not False. Server default: False
  * `text_format` \- `transcribe-stream-2` only. The style for numbers, amounts and times: “written” (digits and symbols, “$25 at 3:30 pm”) or “spoken” (words, “twenty five dollars at three thirty pm”). Server default: “written”. `transcribe-stream-1` refuses the field: in the session’s config, with an invalid_config error that ends the session (ASRRealtimeError); in a mid-session `configure`, with a configured event whose ok is False, and the session goes on without any of that update applied
  * `primary_speaker` \- `transcribe-stream-2` only. True transcribes the person speaking to your agent and leaves out other voices in the background. Server default: False. Can also be changed in a mid-session `configure`. `transcribe-stream-1` refuses the field: in the session’s config with an invalid_config error that ends the session (ASRRealtimeError); in a `configure` with a configured event whose ok is False
  * `verbatim` \- `transcribe-stream-2` only. False removes fillers (“um”, “uh”), stutters, accidental repetitions and short false starts from the text. Server default: True. Set it when the session starts; changing it in a mid-session `configure` has no effect on the output and may be rejected. `transcribe-stream-1` refuses the field: in the session’s config with an invalid_config error that ends the session (ASRRealtimeError); in a `configure` with a configured event whose ok is False
  * `diarization_mode` \- `transcribe-stream-2` only. “standard” or “pro” (enhanced separation of several speakers, only while diarize is on). Pro is an add-on of +$0.06 per session hour, billed while it is active; switching back to “standard” or turning diarize off mid-session keeps the add-on for the rest of the session. Speaker numbers in drafts are provisional. Server default: “standard”. Can also be changed in a mid-session `configure`. `transcribe-stream-1` refuses the field: in the session’s config with an invalid_config error that ends the session (ASRRealtimeError); in a `configure` with a configured event whose ok is False
  * `vad_events` \- Send vad events (voice activity, up to 10 per second). Server default: False
  * `eot_events` \- Send eot_prob events (end-of-turn likelihood). Server default: False



## ASRContextItem Objects
    
    
    class ASRContextItem(BaseModel)
    

One line of conversation given to the server as context. **Attributes** :

  * `role` \- Who said it: “user” or “assistant”
  * `text` \- What was said (up to 2000 characters)



## ASRContext Objects
    
    
    class ASRContext(BaseModel)
    

Conversation context that helps the server recognize names and follow-ups. **Attributes** :

  * `history` \- Earlier conversation, oldest first (up to 32 items). Only accepted at session start; add lines later with context_add
  * `terms` \- Names, products and jargon to recognize (up to 100 terms of up to 32 characters)



## ASRRealtimeConfig Objects
    
    
    class ASRRealtimeConfig(BaseModel)
    

Configuration for a realtime speech-to-text session. **Attributes** :

  * `sample_rate` \- Sample rate of the audio you send, in Hz. The server converts other rates to 16000, so you never need to resample. Default: 16000
  * `turn_detection` \- Turn detection settings. Default: None (server defaults)
  * `results` \- Result settings. Default: None (server defaults)
  * `context` \- Conversation history and custom vocabulary. Default: None
  * `language_hints` \- `transcribe-stream-2` only. The language you expect in the session, as a language code such as `["en"]`, so accented speech is transcribed in the right language. The server currently takes only one language. More, or a code it does not support, is an invalid_config error that ends the session (ASRRealtimeError). It accepts some other spellings (“en-US”, “english”) and `session_started.config` shows the code in effect. `transcribe-stream-1` ignores the field without an error. Default: None (not sent)
  * `client_reference_id` \- Your own ID for the session (up to 256 characters). Recorded with the session; not sent back. Default: None



## ASRFinalizeEvent Objects
    
    
    class ASRFinalizeEvent(BaseModel)
    

Commit the current turn now (push-to-talk: the button was released). **Attributes** :

  * `type` \- Message type identifier, always “finalize”



## ASRAgentSpeakingEvent Objects
    
    
    class ASRAgentSpeakingEvent(BaseModel)
    

Tell the server whether your voice agent is speaking (auto mode). While the agent speaks, a short acknowledgement from the user produces user_backchannel instead of user_turn_taken. **Attributes** :

  * `type` \- Message type identifier, always “agent_speaking”
  * `speaking` \- True when you commit to playing a reply; False when its last sample has played or you stop it



## ASRContextAddEvent Objects
    
    
    class ASRContextAddEvent(BaseModel)
    

Add conversation context, typically each line your agent speaks. **Attributes** :

  * `type` \- Message type identifier, always “context_add”
  * `items` \- Conversation items, oldest first (up to 32)
  * `reset_history` \- First drop the items you added before. Default: False



## ASRConfigureEvent Objects
    
    
    class ASRConfigureEvent(BaseModel)
    

Change settings during the session. Answered by a configured event. **Attributes** :

  * `type` \- Message type identifier, always “configure”
  * `turn_detection` \- Turn detection changes; omitted fields keep their values
  * `results` \- Result changes; omitted fields keep their values. `verbatim` is set when the session starts: changing it here has no effect on the output and may be rejected
  * `context` \- Only `terms` is accepted here; it replaces the list of terms
  * `language_hints` \- `transcribe-stream-2` only. The language you expect from now on, such as `["en"]`; `[]` clears the hint and returns to automatic detection, None keeps the current hint. It applies to turns that open after the configured event. An invalid hint is a configured event whose ok is False, and the previous hint stays. The configured event’s config shows the hint in effect (“ja-JP” comes back as “ja”)



## ASRKeepaliveEvent Objects
    
    
    class ASRKeepaliveEvent(BaseModel)
    

Keep an idle session open. Rarely needed: the SDK’s WebSocket pings already count as client activity. **Attributes** :

  * `type` \- Message type identifier, always “keepalive”



## ASRWord Objects
    
    
    class ASRWord(BaseModel)
    

A word of a committed transcript with its position in the audio. **Attributes** :

  * `text` \- The word
  * `start_ms` \- Where the word starts, in milliseconds of session audio
  * `end_ms` \- Where the word ends, in milliseconds of session audio



## ASRDraftSpeakerTurn Objects
    
    
    class ASRDraftSpeakerTurn(BaseModel)
    

One speaker’s part of a draft (with `speaker_turns=True`). The k-th entry belongs to the k-th speaker tag in the draft’s text. **Attributes** :

  * `speaker` \- Speaker label such as “speaker:0”
  * `confidence` \- Confidence in the speaker label, 0 to 1. None when unscored
  * `new` \- True the first time this speaker number appears in any text of the session



## ASREagerSpeakerTurn Objects
    
    
    class ASREagerSpeakerTurn(BaseModel)
    

One speaker’s part of an eager_end_of_turn (with `speaker_turns=True`). **Attributes** :

  * `speaker` \- Speaker label such as “speaker:0”
  * `text` \- This speaker’s part of the text, without tags
  * `confidence` \- Confidence in the speaker label, 0 to 1. None when unscored
  * `new` \- True the first time this speaker number appears in any text of the session



## ASRCommittedSpeakerTurn Objects
    
    
    class ASRCommittedSpeakerTurn(BaseModel)
    

One speaker’s part of a committed turn (with `speaker_turns=True`). **Attributes** :

  * `speaker` \- Speaker label such as “speaker:0”
  * `text` \- This speaker’s part of the text, without tags
  * `start` \- Start in seconds. Only with `ignore_timestamps=False` when words fall in this part; None otherwise
  * `end` \- End in seconds, present with start
  * `confidence` \- Confidence in the speaker label, 0 to 1. None when unscored
  * `new` \- True the first time this speaker number appears in any text of the session



## ASRSessionStartedEvent Objects
    
    
    class ASRSessionStartedEvent(_ServerEvent)
    

The session is ready; audio is sent after this event. **Attributes** :

  * `type` \- Event type identifier, always “session_started”
  * `seq` \- Sequence number, increasing by one per server message
  * `session_id` \- The session’s ID
  * `request_id` \- Identifier of this request; quote it when reporting a problem
  * `config` \- The configuration in effect, with defaults filled in
  * `limits` \- Session limits (max_session_ms, max_turn_ms, max_frame_bytes)



## ASRSpeechStartEvent Objects
    
    
    class ASRSpeechStartEvent(_ServerEvent)
    

A turn opened on voice activity. In auto mode noise and other voices open turns too: wait for user_turn_taken before treating it as the user’s turn. **Attributes** :

  * `type` \- Event type identifier, always “speech_start”
  * `seq` \- Sequence number
  * `turn_index` \- The turn that opened, counting from 0
  * `audio_ms` \- Where the turn starts, slightly before the speech



## ASRUserTurnTakenEvent Objects
    
    
    class ASRUserTurnTakenEvent(_ServerEvent)
    

Auto mode: the server judged that the user is taking their turn. For a voice agent that is speaking, this is the signal to stop (barge-in). **Attributes** :

  * `type` \- Event type identifier, always “user_turn_taken”
  * `seq` \- Sequence number
  * `turn_index` \- The turn the user took
  * `audio_ms` \- Where the server judged that the user took the turn



## ASRDraftEvent Objects
    
    
    class ASRDraftEvent(_ServerEvent)
    

Live draft of the open turn (with `drafts=True`). Not final. **Attributes** :

  * `type` \- Event type identifier, always “draft”
  * `seq` \- Sequence number
  * `turn_index` \- The open turn
  * `text` \- The whole turn so far. Replaces the previous draft
  * `settled_text` \- The beginning of text that the server is confident will not change. Often empty
  * `speaker_turns` \- One entry per speaker tag in text, with `speaker_turns=True` and diarize not False; None otherwise
  * `language` \- English name of the detected language. None if not identified
  * `language_code` \- ISO 639-1 code of the detected language. None if not identified
  * `audio_ms` \- The audio position the draft covers up to
  * `audio_received_ms` \- Audio received so far
  * `audio_processed_ms` \- Audio processed so far
  * `audio_committed_ms` \- Audio covered by committed turns so far



## ASREagerEndOfTurnEvent Objects
    
    
    class ASREagerEndOfTurnEvent(_ServerEvent)
    

The turn has probably ended (auto mode with `eager=True`). Start preparing your response; a turn_resumed event cancels it. **Attributes** :

  * `type` \- Event type identifier, always “eager_end_of_turn”
  * `seq` \- Sequence number
  * `turn_index` \- The turn that probably ended
  * `text` \- Exactly what committed will say unless turn_resumed follows. Can be empty
  * `speaker_turns` \- As committed will give them, without start and end, unless turn_resumed follows. Only with `speaker_turns=True` and diarize not False; None otherwise
  * `language` \- English name of the detected language. None if not identified
  * `language_code` \- ISO 639-1 code of the detected language. None if not identified
  * `audio_ms` \- The audio position of the signal



## ASRTurnResumedEvent Objects
    
    
    class ASRTurnResumedEvent(_ServerEvent)
    

The speaker went on after eager_end_of_turn: discard that text. **Attributes** :

  * `type` \- Event type identifier, always “turn_resumed”
  * `seq` \- Sequence number
  * `turn_index` \- The turn that resumed



## ASRUserBackchannelEvent Objects
    
    
    class ASRUserBackchannelEvent(_ServerEvent)
    

Auto mode, while your agent speaks: the user only acknowledged (“mm-hm”). **Attributes** :

  * `type` \- Event type identifier, always “user_backchannel”
  * `seq` \- Sequence number
  * `turn_index` \- The open turn, or the index the next turn will get
  * `audio_ms` \- Where the acknowledgement is in the audio



## ASRCommittedEvent Objects
    
    
    class ASRCommittedEvent(_ServerEvent)
    

The final transcript of a turn. Every turn has exactly one. **Attributes** :

  * `type` \- Event type identifier, always “committed”
  * `seq` \- Sequence number
  * `turn_index` \- The turn that ended
  * `text` \- The final transcript. Can contain speaker tags such as `<|speaker:0|>` and sound tags such as `[laughter]`. Can be empty
  * `words` \- Word timings. Only with `ignore_timestamps=False`; None otherwise
  * `speaker_turns` \- One entry per speaker tag in text, in order. Only with `speaker_turns=True`, diarize not False and a commit that is not degraded; None otherwise
  * `language` \- English name of the detected language. None if not identified
  * `language_code` \- ISO 639-1 code of the detected language. None if not identified
  * `audio_start_ms` \- Where the turn starts in the session audio
  * `audio_end_ms` \- Where the turn ends in the session audio
  * `reason` \- Why the turn ended: “eot”, “finalize”, “silence_timeout”, “max_turn_duration” or “audio_done”. Treat an unknown value like “eot”
  * `degraded` \- True when the final pass failed and the text comes from the last draft
  * `user_turn` \- True for the user’s turn. Decide whether to answer by this field
  * `turn_kind` \- “user”, “backchannel” or “other”
  * `audio_received_ms` \- Audio received so far
  * `audio_processed_ms` \- Audio processed so far
  * `audio_committed_ms` \- Audio covered by committed turns so far



## ASRVadEvent Objects
    
    
    class ASRVadEvent(_ServerEvent)
    

Voice activity (with `vad_events=True`), up to 10 per second. **Attributes** :

  * `type` \- Event type identifier, always “vad”
  * `seq` \- Sequence number
  * `audio_ms` \- The audio position of the score
  * `score` \- Voice activity, from 0 to 1



## ASREotProbEvent Objects
    
    
    class ASREotProbEvent(_ServerEvent)
    

End-of-turn likelihood for display (with `eot_events=True`). **Attributes** :

  * `type` \- Event type identifier, always “eot_prob”
  * `seq` \- Sequence number
  * `turn_index` \- The open turn
  * `audio_ms` \- The audio position of the estimate
  * `prob` \- End-of-turn likelihood, from 0 to 1



## ASRConfiguredEvent Objects
    
    
    class ASRConfiguredEvent(_ServerEvent)
    

The reply to a configure message. **Attributes** :

  * `type` \- Event type identifier, always “configured”
  * `seq` \- Sequence number
  * `ok` \- False means nothing changed
  * `config` \- The configuration in effect
  * `message` \- Why the change was refused, in English. None when ok is True



## ASRProgressEvent Objects
    
    
    class ASRProgressEvent(_ServerEvent)
    

Audio watermarks, sent every 5 seconds while the client sends nothing. **Attributes** :

  * `type` \- Event type identifier, always “progress”
  * `seq` \- Sequence number
  * `audio_received_ms` \- Audio received so far
  * `audio_processed_ms` \- Audio processed so far
  * `audio_committed_ms` \- Audio covered by committed turns so far



## ASRErrorEvent Objects
    
    
    class ASRErrorEvent(_ServerEvent)
    

A recoverable error: the session continues. Errors that end the session are raised as ASRRealtimeError instead. **Attributes** :

  * `type` \- Event type identifier, always “error”
  * `seq` \- Sequence number
  * `code` \- HTTP-style status
  * `error_type` \- Machine-readable error type, e.g. “invalid_request”. Match on this
  * `message` \- A short English description, for humans
  * `request_id` \- Identifier of this request; quote it when reporting a problem
  * `recoverable` \- True when the session continues



## ASRSessionStats Objects
    
    
    class ASRSessionStats(BaseModel)
    

Totals for a finished session. **Attributes** :

  * `audio_ms` \- Audio received in the session
  * `turns` \- Every committed turn, user turn or not
  * `request_id` \- Identifier of this request



## ASRSessionDoneEvent Objects
    
    
    class ASRSessionDoneEvent(_ServerEvent)
    

The session ended normally. Always the last event. **Attributes** :

  * `type` \- Event type identifier, always “session_done”
  * `seq` \- Sequence number
  * `stats` \- Totals for the session



# fishaudio.types.tts

TTS-related types.

## ReferenceAudio Objects
    
    
    class ReferenceAudio(BaseModel)
    

Reference audio for voice cloning/style. **Attributes** :

  * `audio` \- Audio file bytes for the reference sample
  * `text` \- Transcription of what is spoken in the reference audio. Should match exactly what’s spoken and include punctuation for proper prosody.



## Prosody Objects
    
    
    class Prosody(BaseModel)
    

Speech prosody settings (speed, volume and loudness normalization). **Attributes** :

  * `speed` \- Speech speed multiplier. Range: 0.5-2.0. Default: 1.0. For example, 1.5 = 50% faster, 0.8 = 20% slower
  * `volume` \- Volume adjustment in decibels. Range: -20.0 to 20.0. Default: 0.0 (no change). Positive values increase volume, negative values decrease it.
  * `normalize_loudness` \- Whether the API evens out the loudness of the output. None (the default) leaves it out, and the API normalizes; False turns it off. It applies on s3-pro and the S2 family; s1 accepts it with no effect.



#### from_speed_override
    
    
    @classmethod
    def from_speed_override(cls,
                            speed: float,
                            base: Optional["Prosody"] = None) -> "Prosody"
    

Create Prosody with speed override, preserving the rest of base. **Arguments** :

  * `speed` \- Speed value to use
  * `base` \- Base prosody to preserve volume and normalize_loudness from (if any)

**Returns** : New Prosody instance with overridden speed **Raises** :

  * `ValueError` \- speed is not a number from 0.5 to 2.0.



## TTSConfig Objects
    
    
    class TTSConfig(BaseModel)
    

TTS generation configuration. Reusable configuration for text-to-speech requests. Create once, use multiple times. All parameters have sensible defaults. **Attributes** :

  * `format` \- Audio output format. Options: “mp3”, “wav”, “pcm”, “opus”. Default: “mp3”
  * `sample_rate` \- Audio sample rate in Hz. If None, uses format-specific default.
  * `mp3_bitrate` \- MP3 bitrate in kbps. Options: 64, 128, 192. Default: 128
  * `opus_bitrate` \- Opus bitrate in kbps. Options: -1000 (automatic), 24, 32, 48, 64. Defaults to -1000, the same as the API
  * `normalize` \- Whether to normalize/clean the input text. Default: True
  * `language` \- BCP-47 tag of the text’s language, such as “en”, “es-MX” or “zh-CN”. Only changes how text normalization spells out numbers, dates, units and symbols (and word-timestamp alignment); it does not change the voice or accent. Sent as given; the API checks it. Default: None (not sent, the API detects the language of each chunk)
  * `chunk_length` \- Characters per generation chunk. Range: 100-300. Default: 200. Lower values = faster initial response, higher values = better quality
  * `latency` \- Generation mode. Options: “normal” (higher quality), “balanced” (faster), “low” (earlier first audio on s3-pro). Default: “balanced”
  * `reference_id` \- Voice model ID from fish.audio (e.g., “802e3bc2b27e49c2995d23ef70e6ac89”). Find IDs in voice URLs or via voices.list()
  * `references` \- List of reference audio samples for instant voice cloning. Default: []
  * `prosody` \- Speech speed, volume and loudness normalization. Default: None (uses natural prosody)
  * `top_p` \- Nucleus sampling parameter for token selection. Range: 0.0-1.0. Default: 0.7
  * `temperature` \- Randomness in generation. Range: 0.0-1.0. Default: 0.7. Higher = more varied, lower = more consistent
  * `max_new_tokens` \- Maximum number of tokens to generate. Default: 1024
  * `repetition_penalty` \- Penalty for repeated tokens. Default: 1.2
  * `min_chunk_length` \- Minimum chunk length for generation. Default: 50
  * `condition_on_previous_chunks` \- Whether to condition generation on previous chunks. Default: True
  * `early_stop_threshold` \- Threshold for early stopping. Default: 1.0



## TTSRequest Objects
    
    
    class TTSRequest(BaseModel)
    

Request parameters for text-to-speech generation. This model is used internally for WebSocket streaming. For the HTTP API, parameters are passed directly to methods. **Attributes** :

  * `text` \- Text to synthesize into speech
  * `chunk_length` \- Characters per generation chunk. Range: 100-300. Default: 200
  * `format` \- Audio output format. Options: “mp3”, “wav”, “pcm”, “opus”. Default: “mp3”
  * `sample_rate` \- Audio sample rate in Hz. If None, uses format-specific default
  * `mp3_bitrate` \- MP3 bitrate in kbps. Options: 64, 128, 192. Default: 128
  * `opus_bitrate` \- Opus bitrate in kbps. Options: -1000 (automatic), 24, 32, 48, 64. Defaults to -1000, the same as the API
  * `references` \- List of reference audio samples for voice cloning. Default: []
  * `reference_id` \- Voice model ID for using a specific voice. Default: None
  * `normalize` \- Whether to normalize/clean the input text. Default: True
  * `language` \- BCP-47 tag of the text’s language for text normalization. Defaults to None, which leaves the field out of the request
  * `latency` \- Generation mode. Options: “normal”, “balanced”. Default: “balanced” “low” is also accepted; it gives earlier first audio on s3-pro.
  * `prosody` \- Speech speed, volume and loudness normalization. Default: None
  * `top_p` \- Nucleus sampling for token selection. Range: 0.0-1.0. Default: 0.7
  * `temperature` \- Randomness in generation. Range: 0.0-1.0. Default: 0.7
  * `max_new_tokens` \- Maximum number of tokens to generate. Default: 1024
  * `repetition_penalty` \- Penalty for repeated tokens. Default: 1.2
  * `min_chunk_length` \- Minimum chunk length for generation. Default: 50
  * `condition_on_previous_chunks` \- Whether to condition generation on previous chunks. Default: True
  * `early_stop_threshold` \- Threshold for early stopping. Default: 1.0



## StartEvent Objects
    
    
    class StartEvent(BaseModel)
    

WebSocket start event to initiate TTS streaming. **Attributes** :

  * `event` \- Event type identifier, always “start”
  * `request` \- TTS configuration for the streaming session



## TextEvent Objects
    
    
    class TextEvent(BaseModel)
    

WebSocket event to send a text chunk for synthesis. **Attributes** :

  * `event` \- Event type identifier, always “text”
  * `text` \- Text chunk to synthesize



## FlushEvent Objects
    
    
    class FlushEvent(BaseModel)
    

WebSocket event to force immediate audio generation from buffered text. Use this to ensure all buffered text is synthesized without waiting for more input. **Attributes** :

  * `event` \- Event type identifier, always “flush”



## CloseEvent Objects
    
    
    class CloseEvent(BaseModel)
    

WebSocket event to end the streaming session. **Attributes** :

  * `event` \- Event type identifier, always “stop”



## TTSTimestampSegment Objects
    
    
    class TTSTimestampSegment(BaseModel)
    

Timing of one piece of text (usually a word) in generated speech. **Attributes** :

  * `text` \- The text covered by this entry. Punctuation is not included, and languages written without spaces are split per character.
  * `start` \- Start time in seconds
  * `end` \- End time in seconds



## TTSAlignment Objects
    
    
    class TTSAlignment(BaseModel)
    

Timing snapshot for one text chunk. **Attributes** :

  * `segments` \- Timing entries produced so far, with times measured from the start of the chunk’s audio
  * `audio_duration` \- Seconds of the chunk’s audio rendered so far



## TTSTimestampEvent Objects
    
    
    class TTSTimestampEvent(BaseModel)
    

One event from a text-to-speech stream with timestamps. Audio and timing travel together but are not aligned to each other: `audio` is the next piece of the audio file, while `alignment` is the newest timing snapshot for the text chunk `chunk_seq`. Each snapshot replaces the earlier one for the same chunk. The stream objects do this bookkeeping for you and expose the result as `segments`. **Attributes** :

  * `audio` \- Next audio bytes. Join them in arrival order to get the complete audio. May be empty on a closing event that only corrects timings.
  * `content` \- Text of the chunk that `alignment` describes. Long input is split into several chunks.
  * `alignment` \- Newest timing snapshot for chunk `chunk_seq`, or None when there is none yet or the API cannot time this text
  * `chunk_seq` \- Index of the text chunk that `content` and `alignment` describe
  * `chunk_audio_offset_sec` \- Where that chunk starts in the complete audio, in seconds



#### segments
    
    
    @property
    def segments() -> list[TTSTimestampSegment]
    

This event’s snapshot with times measured from the start of the complete audio.

## TTSTimestampResult Objects
    
    
    class TTSTimestampResult(BaseModel)
    

Complete audio together with the timing of its text. The API cannot always time the text, for example when it contains no words (only punctuation or a sound tag such as “[sigh]”). The audio is complete in that case too, but `segments` is empty and `duration` is None. Parts of a long text can also be missing from `segments` for the same reason. **Attributes** :

  * `audio` \- Complete audio as bytes
  * `segments` \- Timing entries (usually words) in speaking order, with times in seconds from the start of `audio`. Empty when the API returned no timings.
  * `duration` \- Length of `audio` in seconds as reported by the API, or None when the API did not report it. The API reports it together with the timings, so it is None when the end of the audio has no timings. It is never measured from `audio`; decode the audio if you need its length in that case.



#### headers
    
    
    @property
    def headers() -> httpx.Headers
    

Headers of the HTTP response, for example `x-fish-trace-id`. Empty on a model that was created without a response.

# fishaudio.types.asr

ASR (Automatic Speech Recognition) related types.

## ASRSegment Objects
    
    
    class ASRSegment(BaseModel)
    

A timestamped segment of transcribed text. **Attributes** :

  * `text` \- The transcribed text for this segment
  * `start` \- Segment start time in seconds
  * `end` \- Segment end time in seconds



## SpeakerTurn Objects
    
    
    class SpeakerTurn(BaseModel)
    

A stretch of the transcript spoken by one speaker. **Attributes** :

  * `speaker` \- Speaker label (e.g., “speaker:0”). Labels identify speakers within one response only
  * `text` \- What the speaker said in this turn, without inline speaker markers
  * `start` \- Turn start time in seconds
  * `end` \- Turn end time in seconds



## ASRResponse Objects
    
    
    class ASRResponse(BaseModel)
    

Response from speech-to-text transcription. **Attributes** :

  * `text` \- Complete transcription of the entire audio
  * `duration` \- Total audio duration in seconds
  * `segments` \- List of timestamped text segments. Empty if include_timestamps=False
  * `language` \- Display name of the transcript’s language (e.g., “English”). None if not returned
  * `language_code` \- Language code of the transcript (e.g., “en”): the detected language, or the requested language if none was detected. None if not returned
  * `request_id` \- Identifier of this request; quote it when reporting a problem with the request. None if not returned
  * `speaker_turns` \- Speaker turns in order, with times in seconds. Returned only by models with speaker diarization, and only if include_timestamps=True; empty if no speech was found. None otherwise



#### duration

Duration in seconds

#### headers
    
    
    @property
    def headers() -> httpx.Headers
    

Headers of the HTTP response, for example `x-fish-trace-id`. Empty on a model that was created without a response.

# fishaudio.types.account

Account-related types (credits, packages, billing usage).

## Credits Objects
    
    
    class Credits(BaseModel)
    

User’s API credit balance. **Attributes** :

  * `id` \- Unique credits record identifier
  * `user_id` \- User identifier
  * `credit` \- Current credit balance (decimal for precise accounting)
  * `created_at` \- Timestamp when the credits record was created
  * `updated_at` \- Timestamp when the credits were last updated
  * `has_phone_sha256` \- Whether the user has a verified phone number. Optional
  * `has_free_credit` \- Whether the user has received free credits. Optional



## Package Objects
    
    
    class Package(BaseModel)
    

User’s prepaid package information. **Attributes** :

  * `id` \- Unique package identifier
  * `user_id` \- User identifier
  * `type` \- Package type identifier
  * `total` \- Total units in the package
  * `balance` \- Remaining units in the package
  * `created_at` \- Timestamp when the package was purchased
  * `updated_at` \- Timestamp when the package was last updated
  * `finished_at` \- Timestamp when the package was fully consumed. None if still active



## BillingUsagePricingBasis Objects
    
    
    class BillingUsagePricingBasis(BaseModel)
    

How the amounts of a billing usage report are valued. **Attributes** :

  * `discounts` \- `after_discounts`: amounts are after refunds and rate discounts
  * `credits` \- `broken_out`: credit packages are shown in their own fields
  * `invoice_authoritative` \- Always `True`: the invoice is authoritative
  * `description` \- The rules above in words. None when the API leaves it out (the schema’s default text is not copied)



## BillingUsageSummary Objects
    
    
    class BillingUsageSummary(BaseModel)
    

Totals of a billing usage report, in USD dollars. A field is `None` when no requested day has data; the four funding fields are also `None` when an available day in the range has no funding breakdown (`source="legacy_stats"`). **Attributes** :

  * `cost_usd` \- Metered usage cost after discounts, before credits or balance
  * `covered_by_credits_usd` \- Part of `cost_usd` covered by credit packages
  * `paid_from_balance_usd` \- Part of `cost_usd` debited from prepaid balance
  * `overage_usd` \- Usage beyond credit packages and prepaid balance
  * `net_of_credits_usd` \- `paid_from_balance_usd + overage_usd`



## BillingUsageItem Objects
    
    
    class BillingUsageItem(BaseModel)
    

One product, model or SKU of one day of billing usage. **Attributes** :

  * `product` \- Product, such as `tts` or `asr`
  * `model` \- Canonical model, such as `s3-pro`. None with `group_by="product"`
  * `category` \- Optional category. None when the SKU has none
  * `sku` \- SKU, such as `tts:s3-pro`. None with `group_by="product"`
  * `unit` \- Unit of `quantity`, such as `bytes` or `seconds`. Optional
  * `pricing` \- `metered`, `included_free` or `deferred_to_invoice`
  * `quantity` \- Refund-adjusted quantity in `unit`, exact. None when unavailable or mixed across units
  * `cost_usd` \- Metered usage cost in USD dollars
  * `covered_by_credits_usd` \- Part covered by credit packages. Optional
  * `paid_from_balance_usd` \- Part debited from prepaid balance. Optional
  * `overage_usd` \- Usage beyond credits and balance. Optional
  * `net_of_credits_usd` \- `paid_from_balance_usd + overage_usd`. Optional



## BillingUsageDay Objects
    
    
    class BillingUsageDay(BaseModel)
    

Billing usage of one UTC day. **Attributes** :

  * `date` \- UTC date, `YYYY-MM-DD`
  * `available` \- Whether data exists for the day. When `False` the amounts are None
  * `source` \- `ledger` or `legacy_stats` (no funding breakdown). Optional
  * `is_partial` \- `True` only for the current UTC day
  * `last_changed_at` \- When the day last changed; compare it to detect restatements. Optional
  * `cost_usd` \- Metered usage cost in USD dollars. Optional
  * `covered_by_credits_usd` \- Part covered by credit packages. Optional
  * `paid_from_balance_usd` \- Part debited from prepaid balance. Optional
  * `overage_usd` \- Usage beyond credits and balance. Optional
  * `net_of_credits_usd` \- `paid_from_balance_usd + overage_usd`. Optional
  * `items` \- Breakdown by SKU or product. Empty on a day with no usage



## BillingUsage Objects
    
    
    class BillingUsage(BaseModel)
    

Daily billing usage of the whole team, across all API keys. Amounts are exact decimals in USD dollars. Invoices are authoritative. A field the API leaves out gets the schema’s default; to keep only the fields the API sent, use `model_dump(mode="json", by_alias=True, exclude_unset=True)`. **Attributes** :

  * `schema_version` \- Response schema version, `"1"`
  * `team_id` \- Team whose usage is returned
  * `from_` \- First UTC date of the report, `YYYY-MM-DD` (`from` on the wire)
  * `to` \- Last UTC date of the report, `YYYY-MM-DD`
  * `timezone` \- Day boundary timezone, `UTC`
  * `invoice_timezone` \- Timezone of the team’s contract invoices
  * `currency` \- `USD`
  * `amount_unit` \- `dollars`
  * `pricing_basis` \- How the amounts are valued. Optional
  * `as_of` \- When the report was made, ISO 8601
  * `summary` \- Totals over the requested days
  * `days` \- One entry per UTC day of the range; with `include_empty_days=False`, days with no usage are left out



Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/sdk/python/types.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/sdk/python/types)

[Resources](https://docs.fish.audio/api-reference/sdk/python/resources)[Webhooks](https://docs.fish.audio/api-reference/sdk/python/webhooks)

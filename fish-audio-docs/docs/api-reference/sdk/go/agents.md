---
url: https://docs.fish.audio/api-reference/sdk/go/agents/
title: Agents - Fish Audio
method: scrapling+scrapegraph
fetched_at: 2026-12-25T14:58:17.032897+00:00
---

# Agents - Fish Audio

> Source: https://docs.fish.audio/api-reference/sdk/go/agents/

## On this page

Back to top

  * fishaudio
  * type AgentsBackgroundSoundsService
    * func (*AgentsBackgroundSoundsService) Create
    * func (*AgentsBackgroundSoundsService) Delete
    * func (*AgentsBackgroundSoundsService) GetPreview
    * func (*AgentsBackgroundSoundsService) List
  * type AgentsCallsService
    * func (*AgentsCallsService) Create
  * type AgentsCampaignsContactsService
    * func (*AgentsCampaignsContactsService) Add
    * func (*AgentsCampaignsContactsService) Clear
    * func (*AgentsCampaignsContactsService) Delete
    * func (*AgentsCampaignsContactsService) Get
    * func (*AgentsCampaignsContactsService) List
  * type AgentsCampaignsService
    * func (*AgentsCampaignsService) Create
    * func (*AgentsCampaignsService) Delete
    * func (*AgentsCampaignsService) Export
    * func (*AgentsCampaignsService) ExportWithParams
    * func (*AgentsCampaignsService) Get
    * func (*AgentsCampaignsService) GetReport
    * func (*AgentsCampaignsService) List
    * func (*AgentsCampaignsService) Pause
    * func (*AgentsCampaignsService) RejudgeOutcomes
    * func (*AgentsCampaignsService) Resume
    * func (*AgentsCampaignsService) Start
    * func (*AgentsCampaignsService) Stop
    * func (*AgentsCampaignsService) Update
  * type AgentsConfigService
    * func (*AgentsConfigService) Get
    * func (*AgentsConfigService) Update
  * type AgentsDataRetentionService
    * func (*AgentsDataRetentionService) Get
    * func (*AgentsDataRetentionService) Update
  * type AgentsDeploymentsService
    * func (*AgentsDeploymentsService) List
  * type AgentsDisclosureClipsService
    * func (*AgentsDisclosureClipsService) Create
    * func (*AgentsDisclosureClipsService) Delete
    * func (*AgentsDisclosureClipsService) List
  * type AgentsDoNotCallService
    * func (*AgentsDoNotCallService) Add
    * func (*AgentsDoNotCallService) Delete
    * func (*AgentsDoNotCallService) List
    * func (*AgentsDoNotCallService) Remove
  * type AgentsIntegrationsConnectionsService
    * func (*AgentsIntegrationsConnectionsService) Attach
    * func (*AgentsIntegrationsConnectionsService) Create
    * func (*AgentsIntegrationsConnectionsService) Delete
    * func (*AgentsIntegrationsConnectionsService) Detach
    * func (*AgentsIntegrationsConnectionsService) Get
    * func (*AgentsIntegrationsConnectionsService) List
    * func (*AgentsIntegrationsConnectionsService) Update
    * func (*AgentsIntegrationsConnectionsService) UpdateCredentials
  * type AgentsIntegrationsProvidersService
    * func (*AgentsIntegrationsProvidersService) List
  * type AgentsIntegrationsService
  * type AgentsKnowledgeFoldersService
    * func (*AgentsKnowledgeFoldersService) Create
    * func (*AgentsKnowledgeFoldersService) Delete
    * func (*AgentsKnowledgeFoldersService) List
    * func (*AgentsKnowledgeFoldersService) Update
  * type AgentsKnowledgeService
  * type AgentsKnowledgeSourcesService
    * func (*AgentsKnowledgeSourcesService) Create
    * func (*AgentsKnowledgeSourcesService) CreateFromURL
    * func (*AgentsKnowledgeSourcesService) Delete
    * func (*AgentsKnowledgeSourcesService) Get
    * func (*AgentsKnowledgeSourcesService) List
    * func (*AgentsKnowledgeSourcesService) ListAgents
    * func (*AgentsKnowledgeSourcesService) Refresh
    * func (*AgentsKnowledgeSourcesService) Update
  * type AgentsLLMModelsService
    * func (*AgentsLLMModelsService) List
  * type AgentsPhoneNumbersAvailableService
    * func (*AgentsPhoneNumbersAvailableService) List
  * type AgentsPhoneNumbersService
    * func (*AgentsPhoneNumbersService) Create
    * func (*AgentsPhoneNumbersService) Delete
    * func (*AgentsPhoneNumbersService) Get
    * func (*AgentsPhoneNumbersService) List
    * func (*AgentsPhoneNumbersService) Update
    * func (*AgentsPhoneNumbersService) UpdateSIPConfig
  * type AgentsService
    * func (*AgentsService) Clone
    * func (*AgentsService) Create
    * func (*AgentsService) Delete
    * func (*AgentsService) Get
    * func (*AgentsService) GetWidget
    * func (*AgentsService) List
    * func (*AgentsService) Publish
    * func (*AgentsService) TestCustomLLM
    * func (*AgentsService) Update
  * type AgentsSessionsService
    * func (*AgentsSessionsService) Create
    * func (*AgentsSessionsService) Delete
    * func (*AgentsSessionsService) End
    * func (*AgentsSessionsService) Get
    * func (*AgentsSessionsService) GetRecording
    * func (*AgentsSessionsService) List
    * func (*AgentsSessionsService) Listen
    * func (*AgentsSessionsService) RerunAnalysis
  * type AgentsTemplatesService
    * func (*AgentsTemplatesService) Get
    * func (*AgentsTemplatesService) List
  * type AgentsTestsBatchesService
    * func (*AgentsTestsBatchesService) Cancel
    * func (*AgentsTestsBatchesService) Create
    * func (*AgentsTestsBatchesService) Get
    * func (*AgentsTestsBatchesService) List
    * func (*AgentsTestsBatchesService) Update
    * func (*AgentsTestsBatchesService) Wait
  * type AgentsTestsFoldersService
    * func (*AgentsTestsFoldersService) Create
    * func (*AgentsTestsFoldersService) Delete
    * func (*AgentsTestsFoldersService) List
    * func (*AgentsTestsFoldersService) Update
  * type AgentsTestsRunsService
    * func (*AgentsTestsRunsService) Get
    * func (*AgentsTestsRunsService) List
  * type AgentsTestsService
    * func (*AgentsTestsService) Attach
    * func (*AgentsTestsService) Create
    * func (*AgentsTestsService) Delete
    * func (*AgentsTestsService) Detach
    * func (*AgentsTestsService) Get
    * func (*AgentsTestsService) List
    * func (*AgentsTestsService) Update
  * type AgentsTestsSettingsService
    * func (*AgentsTestsSettingsService) Get
    * func (*AgentsTestsSettingsService) Update
  * type AgentsTestsToolsService
    * func (*AgentsTestsToolsService) List
  * type AgentsToolsService
    * func (*AgentsToolsService) Create
    * func (*AgentsToolsService) Delete
    * func (*AgentsToolsService) DeletePreviousSigningSecret
    * func (*AgentsToolsService) DeleteSigningSecret
    * func (*AgentsToolsService) Get
    * func (*AgentsToolsService) List
    * func (*AgentsToolsService) ListAgents
    * func (*AgentsToolsService) RotateSigningSecret
    * func (*AgentsToolsService) Test
    * func (*AgentsToolsService) Update
  * type AgentsVersionsService
    * func (*AgentsVersionsService) Get
    * func (*AgentsVersionsService) List
    * func (*AgentsVersionsService) Rollback
    * func (*AgentsVersionsService) Update
  * type AgentsWhatsAppAccountsService
    * func (*AgentsWhatsAppAccountsService) Create
    * func (*AgentsWhatsAppAccountsService) Delete
    * func (*AgentsWhatsAppAccountsService) Get
    * func (*AgentsWhatsAppAccountsService) List
  * type BatchTimeoutError
    * func (*BatchTimeoutError) Error
    * func (*BatchTimeoutError) Is
    * func (*BatchTimeoutError) IsFishAudioError
    * func (*BatchTimeoutError) Timeout
  * type Opt
    * func Null
    * func Value
    * func (Opt[T]) Format
    * func (Opt[T]) Get
    * func (Opt[T]) IsNull
    * func (Opt[T]) IsSet
    * func (Opt[T]) IsZero
    * func (Opt[T]) MarshalJSON
    * func (Opt[T]) Or
    * func (*Opt[T]) UnmarshalJSON
  * type Page
    * func (*Page[T]) All
    * func (Page[T]) Format
    * func (*Page[T]) Iter
    * func (Page[T]) LogValue
    * func (*Page[T]) NextPage
    * func (*Page[T]) RawJSON
  * type PageIter
    * func (*PageIter[T]) Current
    * func (*PageIter[T]) Err
    * func (*PageIter[T]) Next



Go SDK

# Agents

Copy pageCopy page

The Agent API services and their methods

Copy pageCopy page

# fishaudio
    
    
    import "github.com/fishaudio/fish-audio-go"
    

## type AgentsBackgroundSoundsService

AgentsBackgroundSoundsService is client.Agents.BackgroundSounds.
    
    
    type AgentsBackgroundSoundsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsBackgroundSoundsService) Create
    
    
    func (s *AgentsBackgroundSoundsService) Create(ctx context.Context, params *BackgroundSoundsCreateParams, opts ...RequestOptions) (*AgentBackgroundSound, error)
    

Create sends POST /v1/agent/background-sounds. Upload an mp3/wav/ogg/m4a clip, up to 10 MB and 300 seconds. Send multipart/form-data with the file in file. The returned id is what voice.background_sound.custom_asset_id names.

### func (*AgentsBackgroundSoundsService) Delete
    
    
    func (s *AgentsBackgroundSoundsService) Delete(ctx context.Context, assetID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/background-sounds/{asset_id}. Deletes the clip. An agent still naming it in voice.background_sound.custom_asset_id falls back to silence for that ambience at its next session rather than failing the call.

### func (*AgentsBackgroundSoundsService) GetPreview
    
    
    func (s *AgentsBackgroundSoundsService) GetPreview(ctx context.Context, assetID string, opts ...RequestOptions) (*AgentBackgroundSoundPreview, error)
    

GetPreview sends GET /v1/agent/background-sounds/{asset_id}/preview. Get a short-lived URL to play or download an uploaded clip. The URL points to the audio as it plays in calls: transcoded to mono Ogg/Opus and loudness-normalized, not your original upload. It works until expires_at, unless the clip is deleted first; after expires_at, call this again for a fresh one. Treat the URL as a secret and keep it out of logs.

### func (*AgentsBackgroundSoundsService) List
    
    
    func (s *AgentsBackgroundSoundsService) List(ctx context.Context, opts ...RequestOptions) (*Page[AgentBackgroundSound], error)
    

List sends GET /v1/agent/background-sounds. List your team’s uploaded background-ambience clips, newest first. Select one with voice.background_sound.custom_asset_id (preset custom) on an agent’s config.

## type AgentsCallsService

AgentsCallsService is client.Agents.Calls.
    
    
    type AgentsCallsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsCallsService) Create
    
    
    func (s *AgentsCallsService) Create(ctx context.Context, params *PhoneCallCreatePayload, opts ...RequestOptions) (*PhoneCall, error)
    

Create sends POST /v1/agent/phone-calls. Place an outbound call from one of your phone numbers. Platform numbers dial US, Canada or Japan destinations, and a domestic trunk 0 after +81 (e.g. +81080…) is accepted and normalized to E.164 (+8180…). Imported SIP numbers dial through their own termination and may attach custom INVITE headers with sip_headers. Returns immediately with the session queued for dialing. Subscribe to the phone_call.dial_finished webhook or poll GET /v1/agent/sessions/{session_id} for the dial outcome and the leg’s sip_call_id. Ringing is never billed: metering starts when the callee answers. Errors carry a machine-readable reason (e.g. destination_not_allowed, insufficient_credit, concurrency_limit_exceeded). overrides works as on POST /v1/agent/sessions: the agent config this call runs instead of the published one, in the shape of PATCH /v1/agent/agents/{agent_id}/config. Overriding llm.custom, llm.fallback or conversation.transfer_destinations needs the agents:write scope. An agent whose voice.engine is live3 with voice.live3_fallback none answers 422 with reason: “live3_setup_unsupported” when live3 cannot run the call with its overrides applied: a language live3 does not speak, one of live3’s own voices with a language other than English, or a voice that is no Voice Library voice or clone of the workspace. mismatches lists each one as {reason, detail, message}. Nothing is dialed.

## type AgentsCampaignsContactsService

AgentsCampaignsContactsService is client.Agents.Campaigns.Contacts.
    
    
    type AgentsCampaignsContactsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsCampaignsContactsService) Add
    
    
    func (s *AgentsCampaignsContactsService) Add(ctx context.Context, campaignID string, params *CampaignContactsAddPayload, opts ...RequestOptions) (*CampaignContactsAddResult, error)
    

Add sends POST /v1/agent/campaigns/{campaign_id}/contacts. Add up to 10,000 contacts. A row that cannot be called is left out and comes back in rejected with its reason, and the others are added. A number already in the campaign is rejected as duplicate, so sending the same rows again is safe.

### func (*AgentsCampaignsContactsService) Clear
    
    
    func (s *AgentsCampaignsContactsService) Clear(ctx context.Context, campaignID string, opts ...RequestOptions) error
    

Clear sends DELETE /v1/agent/campaigns/{campaign_id}/contacts. Remove every contact of a draft campaign.

### func (*AgentsCampaignsContactsService) Delete
    
    
    func (s *AgentsCampaignsContactsService) Delete(ctx context.Context, campaignID string, contactID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/campaigns/{campaign_id}/contacts/{contact_id}. Place no more calls to a contact. A contact whose call is in progress is removed when that call ends.

### func (*AgentsCampaignsContactsService) Get
    
    
    func (s *AgentsCampaignsContactsService) Get(ctx context.Context, campaignID string, contactID string, opts ...RequestOptions) (*CampaignContact, error)
    

Get sends GET /v1/agent/campaigns/{campaign_id}/contacts/{contact_id}. One contact with every call placed to it.

### func (*AgentsCampaignsContactsService) List
    
    
    func (s *AgentsCampaignsContactsService) List(ctx context.Context, campaignID string, params *CampaignsContactsListParams, opts ...RequestOptions) (*Page[CampaignContactSummary], error)
    

List sends GET /v1/agent/campaigns/{campaign_id}/contacts. A campaign’s contacts in the order they were added, each with its last call.

## type AgentsCampaignsService

AgentsCampaignsService is client.Agents.Campaigns.
    
    
    type AgentsCampaignsService struct {
        Contacts *AgentsCampaignsContactsService
        // contains filtered or unexported fields
    }
    

### func (*AgentsCampaignsService) Create
    
    
    func (s *AgentsCampaignsService) Create(ctx context.Context, params *CampaignCreatePayload, opts ...RequestOptions) (*Campaign, error)
    

Create sends POST /v1/agent/campaigns. Create an outbound campaign as a draft. It calls nobody until it is started. The campaign belongs to the workspace of its phone number, and its agent has to be in that workspace.

### func (*AgentsCampaignsService) Delete
    
    
    func (s *AgentsCampaignsService) Delete(ctx context.Context, campaignID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/campaigns/{campaign_id}. Delete a draft, completed or stopped campaign and its contacts. The sessions of its calls stay.

### func (*AgentsCampaignsService) Export
    
    
    func (s *AgentsCampaignsService) Export(ctx context.Context, campaignID string, opts ...RequestOptions) (string, error)
    

Export is ExportWithParams without parameters.

### func (*AgentsCampaignsService) ExportWithParams
    
    
    func (s *AgentsCampaignsService) ExportWithParams(ctx context.Context, campaignID string, params *CampaignsExportParams, opts ...RequestOptions) (string, error)
    

ExportWithParams sends GET /v1/agent/campaigns/{campaign_id}/export. A CSV row per contact, every contact or the ones status, outcome and funnel_step narrow it to: its number, status, calls, next call and outcome, its own variables as var. columns, and the post-call analysis of its last call a person answered (else of its last answered call).

### func (*AgentsCampaignsService) Get
    
    
    func (s *AgentsCampaignsService) Get(ctx context.Context, campaignID string, opts ...RequestOptions) (*Campaign, error)
    

Get sends GET /v1/agent/campaigns/{campaign_id}. One campaign with its counts.

### func (*AgentsCampaignsService) GetReport
    
    
    func (s *AgentsCampaignsService) GetReport(ctx context.Context, campaignID string, opts ...RequestOptions) (*CampaignReport, error)
    

GetReport sends GET /v1/agent/campaigns/{campaign_id}/report. What a campaign’s calls reached (by result, by which call to the contact it was, by the hour it started) and what came of its contacts: the ones a person answered by the outcome their last such call was sorted into, the others by whether they were called and by status.

### func (*AgentsCampaignsService) List
    
    
    func (s *AgentsCampaignsService) List(ctx context.Context, params *CampaignsListParams, opts ...RequestOptions) (*Page[Campaign], error)
    

List sends GET /v1/agent/campaigns. Your team’s campaigns with their counts, newest first.

### func (*AgentsCampaignsService) Pause
    
    
    func (s *AgentsCampaignsService) Pause(ctx context.Context, campaignID string, opts ...RequestOptions) (*Campaign, error)
    

Pause sends POST /v1/agent/campaigns/{campaign_id}/pause. Place no new calls. Calls in progress finish.

### func (*AgentsCampaignsService) RejudgeOutcomes
    
    
    func (s *AgentsCampaignsService) RejudgeOutcomes(ctx context.Context, campaignID string, opts ...RequestOptions) (*CampaignOutcomesOutdated, error)
    

RejudgeOutcomes sends POST /v1/agent/campaigns/{campaign_id}/outcomes/rejudge. Sort the campaign’s earlier calls again under its outcomes as they are now, and charge for each of them. These are the calls that kept their outcome when the campaign’s outcomes changed: outcomes.outdated of Agents.Campaigns.GetReport has their number and price beforehand. Returns how many calls it sorts again in calls and what was charged for them in amount_usd. With no such call, calls is 0 and nothing is charged. The calls are sorted after the answer: the campaign’s outcomes_judging is true until that is done. Asked again for the same outcomes, it charges nothing more. 402 insufficient_credit when the balance does not cover it, 409 outcomes_changed when the outcomes changed while it ran, 503 billing_maintenance while billing is under maintenance: nothing is charged then.

### func (*AgentsCampaignsService) Resume
    
    
    func (s *AgentsCampaignsService) Resume(ctx context.Context, campaignID string, opts ...RequestOptions) (*Campaign, error)
    

Resume sends POST /v1/agent/campaigns/{campaign_id}/resume. Dial again. A campaign the platform paused is checked first and stays paused, with its reason, while the cause still holds.

### func (*AgentsCampaignsService) Start
    
    
    func (s *AgentsCampaignsService) Start(ctx context.Context, campaignID string, opts ...RequestOptions) (*Campaign, error)
    

Start sends POST /v1/agent/campaigns/{campaign_id}/start. Start a draft. It runs at once, or is scheduled when start_at is still ahead. Calling it again changes nothing.

### func (*AgentsCampaignsService) Stop
    
    
    func (s *AgentsCampaignsService) Stop(ctx context.Context, campaignID string, opts ...RequestOptions) (*Campaign, error)
    

Stop sends POST /v1/agent/campaigns/{campaign_id}/stop. End the campaign for good: contacts still waiting are canceled, and calls in progress finish. A stopped campaign cannot be resumed.

### func (*AgentsCampaignsService) Update
    
    
    func (s *AgentsCampaignsService) Update(ctx context.Context, campaignID string, params *CampaignUpdatePayload, opts ...RequestOptions) (*Campaign, error)
    

Update sends PATCH /v1/agent/campaigns/{campaign_id}. Change the fields sent. A draft takes any of them. A scheduled, running or completed campaign takes name, max_concurrency, voicemail_message_on and calling_hours.excluded_dates. A paused one also takes agent_id, phone_number_ids, calling_hours and default_dynamic_variables. outcomes and contact_fields can change in every status.

## type AgentsConfigService

AgentsConfigService is client.Agents.Config.
    
    
    type AgentsConfigService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsConfigService) Get
    
    
    func (s *AgentsConfigService) Get(ctx context.Context, agentID string, opts ...RequestOptions) (*AgentConfig, error)
    

Get sends GET /v1/agent/agents/{agent_id}/config. Read the agent’s current draft configuration — the state the next publish will freeze. Sessions run the live version (is_live: true in the versions endpoints), not the draft, and after a rollback the live version is not necessarily the newest one. Webhook signing secrets are write-only and reported as has_secret.

### func (*AgentsConfigService) Update
    
    
    func (s *AgentsConfigService) Update(ctx context.Context, agentID string, params *AgentConfigPatch, opts ...RequestOptions) (*AgentConfig, error)
    

Update sends PATCH /v1/agent/agents/{agent_id}/config. Patch the draft configuration section by section; omitted sections keep their value. Changes only affect live sessions after the next publish. prompt.system_prompt is limited to 64000 tokens, fewer on a model that lists a smaller max_system_prompt_tokens (see List LLM Models), and 32000 when the agent runs realtime-1-mini in realtime mode (422 beyond). Keeping it under 2000 tokens is recommended for latency and cost. voice.voice_id accepts any public voice model id. voice.speaking_language accepts any of the 52 supported ISO 639-1 codes (the same set the console offers, see the Voice & language docs); anything else is 422. voice.expressive (default true) enables richer expressive delivery (emotion steering, laughter and sounds, pauses); off keeps the standard delivery. The asr section configures speech recognition. asr.model picks the model when voice.engine is fish_tts: fish_audio:transcribe-stream-2 or fish_audio:transcribe-stream-1 (Fish realtime recognition, which also decides end of turn and whether the caller is interrupting), or deepgram:nova-3. Under live3, speech recognition is managed automatically by the platform. Its former id fish_audio:transcribe-1-pro-realtime is still accepted and reads back as fish_audio:transcribe-stream-1. asr.multilingual (default false) lets recognition follow callers who switch language mid-call, off tells the recognizer to expect voice.speaking_language (models other than deepgram:nova-3 may still transcribe clear speech in another language). asr.strict_language (default false) enforces voice.speaking_language whatever asr.multilingual says: speech recognized as another language reaches the agent as [unintelligible speech]. Language is detected per utterance, so a short or heavily accented phrase in the speaking language can occasionally be detected as another language and replaced too. Only enable it when you explicitly need to stop the agent from understanding other languages. asr.keyterms is a recognition vocabulary of up to 50 plain terms (brand names, product terms, personal names), each at most 100 characters with no commas or semicolons. [] clears it and 20-50 focused terms work best. voice.background_sound sets a looping ambience the worker mixes under the agent’s voice: preset is off (default) or one of office, call_center, restaurant, cafe, city_street, phone_line, phone_line_digital, custom. volume (0-1, default 0.15) is the ambience’s gain relative to the voice. custom_asset_id names a clip uploaded through POST /v1/agent/background-sounds; required with preset: “custom”, refused otherwise (422). Replaces the whole object; an explicit null resets it to off. tool_ids and knowledge_source_ids replace their attachment lists wholesale and every id must resolve, else 422. The knowledge_sources list a config read returns under knowledge_base is read-only (422 if sent): drop it before sending a read knowledge_base back. llm.custom points the agent at your own OpenAI-compatible endpoint; mutually exclusive with llm.model, cleared with an explicit null. Its response_timeout_ms (1000-60000, default 10000 ms, i.e. 10 seconds, when not set) is how long each request waits for the endpoint to start its response; omitted, the stored value is kept. llm.fallback sets what the agent tries after its model fails: platform (default), manual (models in order, 1 to 3) or off. In manual, each model and primary (the agent’s own model) take optional ttft_timeout_ms (500-30000, default 5000 ms, i.e. 5 seconds, when not set) and total_timeout_ms (1000-120000, at least ttft_timeout_ms when both are set, no limit when not set), and the first model can set parallel.kick_in_ms (300-10000, default 1500) to run alongside the agent’s own model. The response is the draft as stored, which can differ from the request: - Every field comes back. Omitted fields keep their value or default. - asr.keyterms and voice.pronunciation_dictionary_ids are trimmed and de-duplicated in order. tool_ids is de-duplicated in order. - A tool that was archived drops out of tool_ids at the next tools write. - conversation.interruption_ignore_phrases collapses inner spaces and drops case-insensitive duplicates. - conversation.timezone, transfer phone numbers and transfer text fields are trimmed. - conversation.eagerness and conversation.response_wait_ms move together. The wait wins when both are sent, and the tier is derived from it. - conversation.response_max_wait_ms: 0 reads back as null (automatic). - conversation.backchannel keeps the fields you omit. strength: null goes back to the speech engine’s own setting. - conversation.reengage keeps the fields you omit, and conversation.reengage.schedule reads back as conversation.reengage.steps. - conversation also returns reengage_enabled, copied from reengage.enabled. It is deprecated. - knowledge_base.enabled becomes true when you attach sources and omit it. - llm.custom.base_url drops a trailing / and /chat/completions. llm.custom.model is trimmed. Setting llm.custom resets llm.model to the platform default. - Secrets read back as has_secret, and llm.custom.api_key as null. - voice.voice_id reads back as the name while the agent speaks one of the live3 voices. Switching voice.engine to fish_tts returns it to the agent’s Voice Library voice, and switching back to live3 restores the name. A new agent, and one still on the default voice when it switches to live3, starts on clara. - voice.live3_voice is deprecated and mirrors that name capitalized (Clara), null when voice.voice_id is a Voice Library voice. - voice also returns keyterms, multilingual_asr and asr_model copied from asr. They are deprecated. - config_hash and updated_at are set by the server. Compare against this response, or against config_hash, rather than the request body. Publishing never rewrites these values.

## type AgentsDataRetentionService

AgentsDataRetentionService is client.Agents.DataRetention.
    
    
    type AgentsDataRetentionService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsDataRetentionService) Get
    
    
    func (s *AgentsDataRetentionService) Get(ctx context.Context, agentID string, opts ...RequestOptions) (*AgentDataRetention, error)
    

Get sends GET /v1/agent/agents/{agent_id}/data-retention. Read how long this agent’s session content (transcripts, recordings, analysis and caller details) is kept, along with the team policy that bounds it. hours is the agent’s own setting (null follows the team default, 0 deletes content right after each call). effective_hours is the duration applied to new sessions after clamping against the team policy (null means content is kept indefinitely). Call duration and billing records are always kept. Requires an API key with the agents:read scope (or a classic key).

### func (*AgentsDataRetentionService) Update
    
    
    func (s *AgentsDataRetentionService) Update(ctx context.Context, agentID string, params *AgentDataRetentionUpdatePayload, opts ...RequestOptions) (*AgentDataRetentionUpdateResult, error)
    

Update sends PUT /v1/agent/agents/{agent_id}/data-retention. Set how long this agent’s session content is kept, in integer hours. Pass 0 to delete content right after each call (once post-call processing finishes), or null to reset the agent to the team default. Values outside [policy.min_hours, policy.max_hours] are rejected with 422. Data retention is an agent-level compliance setting and is not versioned: changes apply to new sessions immediately and do not move on publish or rollback. Shortening the period also shortens the agent’s existing unpurged sessions (reported in rescheduled_sessions) and cannot be undone. Lengthening the period or resetting to indefinite only applies to new sessions. Requires an API key with the agents:write scope (or a classic key) created by an active team owner or admin. Calls made with a key whose creator is not currently an active owner or admin of the team return 403.

## type AgentsDeploymentsService

AgentsDeploymentsService is client.Agents.Deployments.
    
    
    type AgentsDeploymentsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsDeploymentsService) List
    
    
    func (s *AgentsDeploymentsService) List(ctx context.Context, agentID string, params *DeploymentsListParams, opts ...RequestOptions) (*Page[AgentDeployment], error)
    

List sends GET /v1/agent/agents/{agent_id}/deployments. Every change of the agent’s live version, newest first: each publish that created a version and each rollback. Use it to see what was live when, and who or what moved it (source: console, api, or unknown for changes from before deployments were recorded). Paginate with cursor (from next_cursor) or page; the two are mutually exclusive.

## type AgentsDisclosureClipsService

AgentsDisclosureClipsService is client.Agents.DisclosureClips.
    
    
    type AgentsDisclosureClipsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsDisclosureClipsService) Create
    
    
    func (s *AgentsDisclosureClipsService) Create(ctx context.Context, params *DisclosureClipsCreateParams, opts ...RequestOptions) (*AgentDisclosureClip, error)
    

Create sends POST /v1/agent/disclosure-clips. Upload a recording of your disclosure as an mp3/wav/ogg/m4a clip, up to 10 MB and 90 seconds. Send multipart/form-data with the file in file. The returned id is what prompt.disclosure.audio_asset_id names.

### func (*AgentsDisclosureClipsService) Delete
    
    
    func (s *AgentsDisclosureClipsService) Delete(ctx context.Context, assetID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/disclosure-clips/{asset_id}. Deletes the clip. An agent still naming it in prompt.disclosure.audio_asset_id says no disclosure from its next session on, rather than failing the call.

### func (*AgentsDisclosureClipsService) List
    
    
    func (s *AgentsDisclosureClipsService) List(ctx context.Context, opts ...RequestOptions) (*Page[AgentDisclosureClip], error)
    

List sends GET /v1/agent/disclosure-clips. List your team’s uploaded disclosure clips, newest first. Select one with prompt.disclosure.audio_asset_id (mode audio) on an agent’s config.

## type AgentsDoNotCallService

AgentsDoNotCallService is client.Agents.DoNotCall.
    
    
    type AgentsDoNotCallService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsDoNotCallService) Add
    
    
    func (s *AgentsDoNotCallService) Add(ctx context.Context, params *DoNotCallAddParams, opts ...RequestOptions) (*DoNotCallAddResult, error)
    

Add sends POST /v1/agent/do-not-call. Put up to 10,000 numbers on the list. Outbound calls from the workspace to a listed number are refused with the reason do_not_call. Numbers already on the list are left as they are, a number sent twice counts once, and values that are not numbers in E.164 come back in invalid while the rest are added.

### func (*AgentsDoNotCallService) Delete
    
    
    func (s *AgentsDoNotCallService) Delete(ctx context.Context, entryID string, params *DoNotCallDeleteParams, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/do-not-call/{entry_id}. Take one entry off the list. Its number can be called again.

### func (*AgentsDoNotCallService) List
    
    
    func (s *AgentsDoNotCallService) List(ctx context.Context, params *DoNotCallListParams, opts ...RequestOptions) (*Page[DoNotCallEntry], error)
    

List sends GET /v1/agent/do-not-call. The numbers a workspace’s outbound calls never dial, newest first. A number gets on the list when the person asks not to be called again during an outbound call, or when you add it.

### func (*AgentsDoNotCallService) Remove
    
    
    func (s *AgentsDoNotCallService) Remove(ctx context.Context, params *DoNotCallRemoveParams, opts ...RequestOptions) (*DoNotCallRemoveResult, error)
    

Remove sends POST /v1/agent/do-not-call/remove. Take up to 10,000 numbers off the list by number. They can be called again.

## type AgentsIntegrationsConnectionsService

AgentsIntegrationsConnectionsService is client.Agents.Integrations.Connections.
    
    
    type AgentsIntegrationsConnectionsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsIntegrationsConnectionsService) Attach
    
    
    func (s *AgentsIntegrationsConnectionsService) Attach(ctx context.Context, connectionID string, agentID string, params *IntegrationAttachPayload, opts ...RequestOptions) (*AgentIntegrationAttachment, error)
    

Attach sends PUT /v1/agent/integration-connections/{connection_id}/agents/{agent_id}. Attach a connection to an agent, or change the settings of an attachment the agent already has. The agent must be in the connection’s workspace, otherwise it is a 404 “Agent not found”. A new attachment starts from defaults for the fields you leave out: the provider’s default tools enabled, confirm_before_write true and pre_tool_speech {“mode”: “auto”}. For an existing attachment only the fields you send change; settings is merged into the stored settings. Send {} to attach with all defaults. A null value is rejected (omit the field to keep it), and so are unknown tool names and pre_tool_speech.mode: “static”. This writes the agent’s draft, like the config PATCH: calls use the attachment after you publish the agent. The draft’s config_hash changes, so a publish that still sends the earlier expected_config_hash gets a 409. Read what an agent has attached from tools.integrations in its config.

### func (*AgentsIntegrationsConnectionsService) Create
    
    
    func (s *AgentsIntegrationsConnectionsService) Create(ctx context.Context, params *IntegrationConnectionCreate, opts ...RequestOptions) (*IntegrationConnection, error)
    

Create sends POST /v1/agent/integration-connections. Connect a provider with a token you paste: Cal.com or Calendly. Fish checks the token with the provider first, read-only, and stores it encrypted only if the check passes. The connection is created in workspace_id, or in the default workspace of the API key’s owner when you leave it out, and comes back without the token. A workspace_id that is not one of your team’s returns 404. Only providers that take a token can be created here: Cal.com and Calendly. Google Calendar connects through OAuth; connect it in the dashboard (asking for it here returns 422 with reason oauth_provider). A provider_key Fish does not know also returns 422, as does a token the provider refuses: the response carries reason (for example not_connected or missing_scope) and a message you can show. Each team can make 30 of these calls per minute; the 31st within the same minute returns 429 and the count starts again the next minute.

### func (*AgentsIntegrationsConnectionsService) Delete
    
    
    func (s *AgentsIntegrationsConnectionsService) Delete(ctx context.Context, connectionID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/integration-connections/{connection_id}. Delete a connection. It is refused with 409 while any agent’s draft config still has it attached; detach it from those agents first (the 409 names them). A connection that only a published version still uses can be deleted, but calls on that version can no longer use its tools, and rolling back to it is refused with 409. The provider token is not revoked for connections created with a pasted token; revoke it at the provider. Deleting is permanent.

### func (*AgentsIntegrationsConnectionsService) Detach
    
    
    func (s *AgentsIntegrationsConnectionsService) Detach(ctx context.Context, connectionID string, agentID string, opts ...RequestOptions) error
    

Detach sends DELETE /v1/agent/integration-connections/{connection_id}/agents/{agent_id}. Remove a connection from an agent’s draft. It is a 404 when the agent does not have the connection attached (“Integration is not attached to this agent”), or when the agent is not in the connection’s workspace. This writes the agent’s draft: published versions keep the attachment until you publish again. The draft’s config_hash changes, so a publish that still sends the earlier expected_config_hash gets a 409.

### func (*AgentsIntegrationsConnectionsService) Get
    
    
    func (s *AgentsIntegrationsConnectionsService) Get(ctx context.Context, connectionID string, opts ...RequestOptions) (*IntegrationConnection, error)
    

Get sends GET /v1/agent/integration-connections/{connection_id}. Fetch one integration connection of your team: its status, the account it belongs to, its settings and the agents that have it attached. Credentials are never returned.

### func (*AgentsIntegrationsConnectionsService) List
    
    
    func (s *AgentsIntegrationsConnectionsService) List(ctx context.Context, params *IntegrationsConnectionsListParams, opts ...RequestOptions) (*Page[IntegrationConnection], error)
    

List sends GET /v1/agent/integration-connections. List your team’s integration connections across all workspaces, newest first. Each connection says which workspace it lives in and which agents have it attached (used_by, counted within the connection’s own workspace). Credentials are never returned. Filter with provider_key. Paginate with cursor (follow next_cursor while has_more is true) or with page for offset pagination with a total count — the two are mutually exclusive.

### func (*AgentsIntegrationsConnectionsService) Update
    
    
    func (s *AgentsIntegrationsConnectionsService) Update(ctx context.Context, connectionID string, params *IntegrationConnectionUpdate, opts ...RequestOptions) (*IntegrationConnection, error)
    

Update sends PATCH /v1/agent/integration-connections/{connection_id}. Rename a connection or change its settings. Leave a field out to keep its value; sending null is a 422. settings is merged into the stored settings key by key rather than replacing them. A setting the provider knows is checked: a value of the wrong kind or out of range is a 422. A setting key the provider does not know is not rejected; it is stored as sent and has no effect on the connection’s tools. Renaming also updates the connection name shown in the draft config of every agent that has it attached; published versions keep the name they were published with. Works on any of your team’s connections, including Google Calendar ones connected in the dashboard.

### func (*AgentsIntegrationsConnectionsService) UpdateCredentials
    
    
    func (s *AgentsIntegrationsConnectionsService) UpdateCredentials(ctx context.Context, connectionID string, params *IntegrationCredentialReplacePayload, opts ...RequestOptions) (*IntegrationConnection, error)
    

UpdateCredentials sends PUT /v1/agent/integration-connections/{connection_id}/credentials. Swap the token of a Cal.com or Calendly connection in place. The connection keeps its id and stays attached to its agents. Fish checks the new token with the provider first, read-only: it must belong to the same provider account, otherwise the call returns 422 with reason account_mismatch and the old token stays. A Google Calendar connection has no token to replace: it returns 422 with reason oauth_connection; reconnect it in the dashboard. A connection of another team returns 404. Each team can make 30 of these calls per minute; the 31st within the same minute returns 429 and the count starts again the next minute.

## type AgentsIntegrationsProvidersService

AgentsIntegrationsProvidersService is client.Agents.Integrations.Providers.
    
    
    type AgentsIntegrationsProvidersService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsIntegrationsProvidersService) List
    
    
    func (s *AgentsIntegrationsProvidersService) List(ctx context.Context, opts ...RequestOptions) (*Page[IntegrationProvider], error)
    

List sends GET /v1/agent/integration-providers. List the third-party providers an agent can connect to: how each one authenticates, what the token form asks for, the tools it adds to an agent and the options it offers. A provider with a credential takes a pasted token; one without it connects in the dashboard, through OAuth or, for a remote MCP server (auth_kind mcp), by its address. An MCP server lists its own tools, so tools is empty for it here. The catalogue is short, so it comes back in one page: has_more is always false.

## type AgentsIntegrationsService

AgentsIntegrationsService is client.Agents.Integrations.
    
    
    type AgentsIntegrationsService struct {
        Providers   *AgentsIntegrationsProvidersService
        Connections *AgentsIntegrationsConnectionsService
        // contains filtered or unexported fields
    }
    

## type AgentsKnowledgeFoldersService

AgentsKnowledgeFoldersService is client.Agents.Knowledge.Folders.
    
    
    type AgentsKnowledgeFoldersService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsKnowledgeFoldersService) Create
    
    
    func (s *AgentsKnowledgeFoldersService) Create(ctx context.Context, params *KnowledgeFolderPayload, opts ...RequestOptions) (*KnowledgeFolder, error)
    

Create sends POST /v1/agent/knowledge-folders. Create a folder in the API key owner’s default workspace. Returns 409 if that workspace already has a folder with the same name (compared exactly, case-sensitive). Put knowledge sources in it by passing folder_id when you create or update them.

### func (*AgentsKnowledgeFoldersService) Delete
    
    
    func (s *AgentsKnowledgeFoldersService) Delete(ctx context.Context, folderID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/knowledge-folders/{folder_id}. Delete a folder, empty or not. The knowledge sources inside it are not deleted: they are taken out of the folder (folder_id becomes null).

### func (*AgentsKnowledgeFoldersService) List
    
    
    func (s *AgentsKnowledgeFoldersService) List(ctx context.Context, params *KnowledgeFoldersListParams, opts ...RequestOptions) (*Page[KnowledgeFolder], error)
    

List sends GET /v1/agent/knowledge-folders. List your team’s knowledge folders across all workspaces, newest first. Folder names are unique per workspace, so two workspaces can each have a “Support” folder: tell them apart by workspace_id. Paginate with cursor (follow next_cursor while has_more is true) or with page for offset pagination with a total count — the two are mutually exclusive. To list the sources in a folder, call GET /v1/agent/knowledge-sources?folder_id=<folder_id>; pass include_total=true there for a count.

### func (*AgentsKnowledgeFoldersService) Update
    
    
    func (s *AgentsKnowledgeFoldersService) Update(ctx context.Context, folderID string, params *KnowledgeFolderPayload, opts ...RequestOptions) (*KnowledgeFolder, error)
    

Update sends PATCH /v1/agent/knowledge-folders/{folder_id}. Rename a folder. The name must be free within the folder’s own workspace (409 otherwise); renaming a folder to its current name succeeds.

## type AgentsKnowledgeService

AgentsKnowledgeService is client.Agents.Knowledge.
    
    
    type AgentsKnowledgeService struct {
        Sources *AgentsKnowledgeSourcesService
        Folders *AgentsKnowledgeFoldersService
        // contains filtered or unexported fields
    }
    

## type AgentsKnowledgeSourcesService

AgentsKnowledgeSourcesService is client.Agents.Knowledge.Sources.
    
    
    type AgentsKnowledgeSourcesService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsKnowledgeSourcesService) Create
    
    
    func (s *AgentsKnowledgeSourcesService) Create(ctx context.Context, params *KnowledgeSourcesCreateParams, opts ...RequestOptions) (*KnowledgeSource, error)
    

Create sends POST /v1/agent/knowledge-sources. Upload a plain-text or Markdown file (UTF-8, up to 1 MB) as a knowledge source; name defaults to the file name. To import a public web page instead, use CreateFromURL. Without agent_id it creates a shared knowledge source: send folder_id to put it in a knowledge folder (otherwise it is created outside any folder; folder_id=root says so explicitly), and attach it to agents via the agent config’s knowledge_base.knowledge_source_ids. With agent_id it creates a private knowledge source of that agent and mounts it on the agent’s draft, so there is nothing to attach afterwards; publish the agent to put it live. Private sources cannot go in a folder. Omit folder_id, pass root, or pass an empty string.

### func (*AgentsKnowledgeSourcesService) CreateFromURL
    
    
    func (s *AgentsKnowledgeSourcesService) CreateFromURL(ctx context.Context, params *KnowledgeSourcesCreateFromURLParams, opts ...RequestOptions) (*KnowledgeSource, error)
    

CreateFromURL sends POST /v1/agent/knowledge-sources. Import a public web page as a knowledge source: the page is fetched during the request and its text becomes the source’s content; name defaults to the page’s title, and source_url keeps the address. Send refresh_frequency (daily or weekly) to have the page read again by itself; without it the source changes only when Agents.Knowledge.Sources.Refresh is called. Page imports and refreshes together are limited to 120 a minute per team (429). To upload a file instead, use Create. To import a whole website, call this once per page, a second or so apart. Without agent_id it creates a shared knowledge source: send folder_id to put it in a knowledge folder (otherwise it is created outside any folder; folder_id=root says so explicitly), and attach it to agents via the agent config’s knowledge_base.knowledge_source_ids. With agent_id it creates a private knowledge source of that agent and mounts it on the agent’s draft, so there is nothing to attach afterwards; publish the agent to put it live. Private sources cannot go in a folder. Omit folder_id, pass root, or pass an empty string.

### func (*AgentsKnowledgeSourcesService) Delete
    
    
    func (s *AgentsKnowledgeSourcesService) Delete(ctx context.Context, sourceID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/knowledge-sources/{source_id}. Delete a knowledge source, shared or private. It is archived: reads of it return 404, and it is taken off the draft of every agent that had it (a private one, off its own agent’s draft). Agents already published keep using it until they are published again, so a live agent does not change under you; to take it off a live agent right away, publish that agent again (any other unpublished changes in its draft go live with it). GET /v1/agent/knowledge-sources/{source_id}/agents lists the agents using it before you delete.

### func (*AgentsKnowledgeSourcesService) Get
    
    
    func (s *AgentsKnowledgeSourcesService) Get(ctx context.Context, sourceID string, opts ...RequestOptions) (*KnowledgeSource, error)
    

Get sends GET /v1/agent/knowledge-sources/{source_id}. Fetch the full text and current revision number of a knowledge source. Use the source ID from the agent’s config for both shared and private sources. If the source has been deleted (archived), the request returns 404.

### func (*AgentsKnowledgeSourcesService) List
    
    
    func (s *AgentsKnowledgeSourcesService) List(ctx context.Context, params *KnowledgeSourcesListParams, opts ...RequestOptions) (*Page[KnowledgeSourceSummary], error)
    

List sends GET /v1/agent/knowledge-sources. List your team’s knowledge sources, newest first: the shared ones and the private ones that belong to a single agent, with no field telling them apart. Paginate with cursor (follow next_cursor while has_more is true) or with page for offset pagination with a total count — the two are mutually exclusive. Filter by folder with folder_id=<id>, which lists shared sources only (private ones are never in a folder); with folder_id=root or no folder_id you get every source, and the ones outside any folder have a null folder_id.

### func (*AgentsKnowledgeSourcesService) ListAgents
    
    
    func (s *AgentsKnowledgeSourcesService) ListAgents(ctx context.Context, sourceID string, opts ...RequestOptions) (*Page[DependentAgent], error)
    

ListAgents sends GET /v1/agent/knowledge-sources/{source_id}/agents. Every agent that references this source in its draft or live version’s configuration — the check before a delete. For a private knowledge source this is at most its own agent, and only while it is mounted.

### func (*AgentsKnowledgeSourcesService) Refresh
    
    
    func (s *AgentsKnowledgeSourcesService) Refresh(ctx context.Context, sourceID string, opts ...RequestOptions) (*KnowledgeSource, error)
    

Refresh sends POST /v1/agent/knowledge-sources/{source_id}/refresh. Read the web page of a source imported with url again and store its text. last_fetched_at moves every time. revision_number goes up only when the page’s text changed: then every attached agent’s draft picks the new revision up. When the text is the same, the content and revision_number stay as they were. 400 for a source made from a file (it has no page to read), and 400 with the reason when the page cannot be read now, in which case the source keeps the content it had. A refresh that works also clears refresh_error and restarts a paused automatic refresh. Page imports and refreshes together are limited to 120 a minute per team (429).

### func (*AgentsKnowledgeSourcesService) Update
    
    
    func (s *AgentsKnowledgeSourcesService) Update(ctx context.Context, sourceID string, params *KnowledgeSourcesUpdateParams, opts ...RequestOptions) (*KnowledgeSource, error)
    

Update sends PATCH /v1/agent/knowledge-sources/{source_id}. Rename the source and/or replace its content by uploading a new file in source (multipart). Replacing content increments revision_number while the id stays stable, and every attached agent’s draft picks it up immediately; published versions pin the revision they were published with, so republish each affected agent to put the new content live — that two-step (sync content, republish) is the nightly content-sync recipe. Send folder_id to move the source into a knowledge folder, or folder_id=root to take it out of its folder; a move alone does not create a revision. Works the same for a private knowledge source, except that it cannot be put in a folder. Uploading the bytes the current revision already holds does not create a new revision. A source imported from a web page (source_url is set) can be renamed and moved, but not given a file: sending source returns 400. Its content changes through Agents.Knowledge.Sources.Refresh, or by itself when refresh_frequency is daily or weekly.

## type AgentsLLMModelsService

AgentsLLMModelsService is client.Agents.LLMModels.
    
    
    type AgentsLLMModelsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsLLMModelsService) List
    
    
    func (s *AgentsLLMModelsService) List(ctx context.Context, opts ...RequestOptions) (*Page[LLMModel], error)
    

List sends GET /v1/agent/llm-models. List the LLMs your team can set as llm.model on an agent’s config, each with its token rates and a reference latency. The rates are set by the LLM providers and change when a provider changes its pricing. The response carries the rates in force now.

## type AgentsPhoneNumbersAvailableService

AgentsPhoneNumbersAvailableService is client.Agents.PhoneNumbers.Available.
    
    
    type AgentsPhoneNumbersAvailableService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsPhoneNumbersAvailableService) List
    
    
    func (s *AgentsPhoneNumbersAvailableService) List(ctx context.Context, params *PhoneNumbersAvailableListParams, opts ...RequestOptions) (*Page[map[string]any], error)
    

List sends GET /v1/agent/available-phone-numbers. Search the purchasable number inventory. Buy an entry with POST /v1/agent/phone-numbers; availability is not a reservation, so a listed number can still be claimed by someone else first.

## type AgentsPhoneNumbersService

AgentsPhoneNumbersService is client.Agents.PhoneNumbers.
    
    
    type AgentsPhoneNumbersService struct {
        Available *AgentsPhoneNumbersAvailableService
        // contains filtered or unexported fields
    }
    

### func (*AgentsPhoneNumbersService) Create
    
    
    func (s *AgentsPhoneNumbersService) Create(ctx context.Context, params PhoneNumbersCreateParams, opts ...RequestOptions) (*PhoneNumber, error)
    

Create sends POST /v1/agent/phone-numbers. provider discriminates two variants. twilio buys a number from the managed inventory: it lands in your default workspace, any agent_id you bind must live there too, and its monthly fee is paid in advance. A whole month is charged before anything is bought (402 costs you nothing). From the next calendar month on the fee is charged on the 1st (UTC), the first time only for the part of that month the purchase has not paid. sip imports a number you already own at your carrier: point your trunk’s origination at our SIP host, provide inbound authentication (digest and/or source CIDRs) and optionally a termination host so the number can place calls; nothing is rented and there is no monthly fee. Either way, 409 means the number is already on the platform, and 502 means the provider or trunk provisioning refused. Nothing is charged and no number is added, so pick another number or correct the trunk settings and try again. If the provider did not answer, the number can stay in error with status_reason provisioning_failed, and releasing it cleans up. 403 with reason: phone_number_limit_reached means your team already holds as many numbers as it may. An account that has never added credit holds one.

### func (*AgentsPhoneNumbersService) Delete
    
    
    func (s *AgentsPhoneNumbersService) Delete(ctx context.Context, phoneNumberID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/phone-numbers/{phone_number_id}. Release a number back to the provider’s inventory and stop its monthly fee. What was already paid is not refunded. This is irreversible: anyone — including other platforms — can buy the number afterwards, so callers who saved it may reach a stranger. The number disappears from this API immediately. 409 while a SIP config update of an imported number is still running, retry shortly.

### func (*AgentsPhoneNumbersService) Get
    
    
    func (s *AgentsPhoneNumbersService) Get(ctx context.Context, phoneNumberID string, opts ...RequestOptions) (*PhoneNumber, error)
    

Get sends GET /v1/agent/phone-numbers/{phone_number_id}. Fetch one phone number, including its current agent binding and provisioning status.

### func (*AgentsPhoneNumbersService) List
    
    
    func (s *AgentsPhoneNumbersService) List(ctx context.Context, params *PhoneNumbersListParams, opts ...RequestOptions) (*Page[PhoneNumberSummary], error)
    

List sends GET /v1/agent/phone-numbers. List your team’s phone numbers, newest first. Released numbers are gone for good and never appear. Look an id up by E.164 with phone_number, or filter with agent_id to see one agent’s numbers. Paginate with cursor (follow next_cursor while has_more is true) or with page for offset pagination with a total count — the two are mutually exclusive.

### func (*AgentsPhoneNumbersService) Update
    
    
    func (s *AgentsPhoneNumbersService) Update(ctx context.Context, phoneNumberID string, params *PhoneNumberUpdatePayload, opts ...RequestOptions) (*PhoneNumber, error)
    

Update sends PATCH /v1/agent/phone-numbers/{phone_number_id}. Change the label and/or repoint the number at another agent — the deployment-pipeline move (rebind from the staging agent to the production one). Send agent_id: null to unbind; unbound numbers ring busy. The agent must live in the number’s workspace. Rebinding is a routing-table update resolved on the next inbound call; nothing about the number itself is reprovisioned. Managed twilio numbers also accept transfer_caller_id, which picks the number a transfer target sees (cold and warm alike), and retry_caller_id_sync to re-apply it after a failed synchronization. Read caller_id_sync_status on the response. Imported sip numbers return 409 for either field because their carrier owns the setting. Every field here is a number setting, not agent config: changes apply from the next call without publishing, and publishing or rolling back the agent never changes them. Cold-transfer caller ID applies once caller_id_sync_status is synced. whatsapp numbers also accept whatsapp_settings, a partial object of the four switches: calling_enabled, messaging_enabled, audio_reply_enabled and typing_indicator_enabled. A key you send changes, a key you omit or send as null stays, and the field itself cannot be null. Changing calling_enabled is also applied at Meta: 409 while the WhatsApp account is not active, 502 when Meta refuses or cannot be reached. Other number types return 409 for whatsapp_settings, and an unknown key returns 422. When one request carries the switches and label or agent_id, everything is checked first and the switches are applied before the label and binding, so a failure at Meta leaves all of them unchanged.

### func (*AgentsPhoneNumbersService) UpdateSIPConfig
    
    
    func (s *AgentsPhoneNumbersService) UpdateSIPConfig(ctx context.Context, phoneNumberID string, params *SIPNumberConfigPayload, opts ...RequestOptions) (*PhoneNumber, error)
    

UpdateSIPConfig sends PUT /v1/agent/phone-numbers/{phone_number_id}/sip-config. Replace the trunk configuration of an imported sip number in place: rotate digest credentials, change the allowed source addresses, or add, update and remove the termination host and its custom SIP headers. Send the complete desired configuration; an empty password beside a set username keeps the stored one. Trunk ids are stable across updates, so calls in flight are not affected. 409 for numbers that are not sip imports or not active.

## type AgentsService

AgentsService is the Agent API: client.Agents.
    
    
    type AgentsService struct {
        Config           *AgentsConfigService
        DataRetention    *AgentsDataRetentionService
        Versions         *AgentsVersionsService
        Deployments      *AgentsDeploymentsService
        Tools            *AgentsToolsService
        Knowledge        *AgentsKnowledgeService
        Tests            *AgentsTestsService
        PhoneNumbers     *AgentsPhoneNumbersService
        WhatsAppAccounts *AgentsWhatsAppAccountsService
        Integrations     *AgentsIntegrationsService
        Sessions         *AgentsSessionsService
        Calls            *AgentsCallsService
        BackgroundSounds *AgentsBackgroundSoundsService
        DisclosureClips  *AgentsDisclosureClipsService
        Campaigns        *AgentsCampaignsService
        DoNotCall        *AgentsDoNotCallService
        LLMModels        *AgentsLLMModelsService
        Templates        *AgentsTemplatesService
        // contains filtered or unexported fields
    }
    

### func (*AgentsService) Clone
    
    
    func (s *AgentsService) Clone(ctx context.Context, agentID string, params *AgentsCloneParams, opts ...RequestOptions) (*Agent, error)
    

Clone sends POST /v1/agent/agents/{agent_id}/clone. Copy an agent into a new draft agent in the same workspace. The body is optional: name (1 to 120 characters, like Create Agent) names the copy; other fields are rejected with 422. Without a name the copy is named <name> copy, with the source name cut to 115 characters so the name stays within 120 and still ends in copy; if that would be identical to the source’s own name, the copy is named <name> copy 2 (cut the same way). The copy keeps the source’s description. It takes the source’s draft configuration (including secrets, tools, integration connections and the data retention setting) and any workspace knowledge sources. It starts unpublished: publish it before creating sessions with it. Public access, allowed origins and session overrides start at their defaults. Not copied: the version history, agent-private knowledge sources, phone numbers and tests. An archived source agent is a 404. Rename the copy with PATCH /v1/agent/agents/{agent_id}.

### func (*AgentsService) Create
    
    
    func (s *AgentsService) Create(ctx context.Context, params *AgentCreatePayload, opts ...RequestOptions) (*Agent, error)
    

Create sends POST /v1/agent/agents. Create an agent, optionally with its full initial configuration inline — one call provisions a ready-to-publish agent. The agent starts as a draft: publish it before creating sessions with it. Send template to start from a published template (see GET /v1/agent/templates). The config is laid in this order, each layer over the one before it, the way PATCH /v1/agent/agents/{agent_id}/config applies a body: the platform defaults, the template’s config in template.language (en when omitted), then the config of this request. A setting you send in config replaces the template’s setting; a list replaces the whole list; variables.defaults replaces the whole map; the objects llm.custom, llm.fallback and webhooks.conversation_init are replaced whole. The values in template.fields are then written into variables.defaults one key at a time, over any default of the same name; an optional field you leave out is written as an empty string, so its {{placeholder}} renders as empty text instead of being read out as written. The result goes through the same checks as a config sent without a template, before anything is created. The agent records the template’s key and current version, which every read of the agent returns as template. A create that fails leaves no agent behind. Errors: 422 when the template does not exist or is not published, has no content in the language (the message lists the languages it has), when fields has a key the template does not declare or leaves a required field out or blank, and when the laid config is not valid. 409 when template.version is sent and is not the template’s current version (the message has the current one); only the latest version is supported for now, and earlier versions will be supported later. The console adds a few rules of its own when it creates an agent from a template: it sets voice.speaking_language and the summary language to the conversation language, switches voice.engine to fish_tts for a language Live 3 does not support, picks a voice for the language when the template names none, sets first_message_mode to fixed when there is a first message and no mode, and fills in company_name-like fields. This endpoint does not: write what you want in config. For example, a template used in zh without voice.speaking_language set in config makes an agent that listens and speaks in the default en. The template’s test cases are not created either; take them from the template and create them with POST /v1/agent/tests.

### func (*AgentsService) Delete
    
    
    func (s *AgentsService) Delete(ctx context.Context, agentID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/agents/{agent_id}. Delete an agent together with its configuration and version history. Its private knowledge sources (scope agent) are deleted (archived) with it and no longer appear in the knowledge source list. Existing session records are retained.

### func (*AgentsService) Get
    
    
    func (s *AgentsService) Get(ctx context.Context, agentID string, opts ...RequestOptions) (*Agent, error)
    

Get sends GET /v1/agent/agents/{agent_id}. Fetch one agent’s profile fields. The draft configuration lives at GET /v1/agent/agents/{agent_id}/config.

### func (*AgentsService) GetWidget
    
    
    func (s *AgentsService) GetWidget(ctx context.Context, agentID string, opts ...RequestOptions) (*AgentWidget, error)
    

GetWidget sends GET /v1/agent/agents/{agent_id}/widget. Unauthenticated display configuration for the embeddable <fish-agent> widget. Only agents published as public are reachable. When the agent restricts origins, the request Origin must match its allowed origins, the same gate as anonymous session creation. Attributes set on the embed tag override every field returned here.

### func (*AgentsService) List
    
    
    func (s *AgentsService) List(ctx context.Context, params *AgentsListParams, opts ...RequestOptions) (*Page[Agent], error)
    

List sends GET /v1/agent/agents. List your team’s agents, newest first. Paginate with cursor (follow next_cursor while has_more is true) or with page for offset pagination with a total count — the two are mutually exclusive.

### func (*AgentsService) Publish
    
    
    func (s *AgentsService) Publish(ctx context.Context, agentID string, params *AgentsPublishParams, opts ...RequestOptions) (*AgentPublishResult, error)
    

Publish sends POST /v1/agent/agents/{agent_id}/publish. Freeze the current draft into an immutable version and make it the live configuration for new sessions. Each new version gets the next version_number. If the draft already matches the live version, no version is created and the live version comes back with created: false. A publish that creates a version is recorded, see List Deployments. The response describes what was published: - version_number and config_hash identify the version. - config is the configuration exactly as published. Check your read-back against it, not against the request you sent. - created tells whether this call made a new version. Publishing copies the draft as it is stored. It does not change any field. Writes do normalize some values, see Update Draft Config. The body is optional: - expected_config_hash publishes only while the draft still has that config_hash. Take it from Get Draft Config or Update Draft Config. On a mismatch the call returns 409 with reason: “draft_changed” and the draft’s current config_hash. Nothing is written. - config applies draft changes first, in the same shape as Update Draft Config. The changes and the publish are one atomic step. If either fails, the draft stays as it was. - With both, expected_config_hash is checked against the draft before config is applied. - version_title and version_description label a new version. An agent whose voice.engine is live3 with voice.live3_fallback none is not published when live3 cannot run its draft: 422 with reason: “live3_setup_unsupported” when the language is not one live3 speaks, one of live3’s own voices meets a language other than English, or the voice is no Voice Library voice or clone of the workspace. mismatches lists each one as {reason, detail, message}. Nothing is written.

### func (*AgentsService) TestCustomLLM
    
    
    func (s *AgentsService) TestCustomLLM(ctx context.Context, agentID string, opts ...RequestOptions) (*AgentCustomLLMTestResult, error)
    

TestCustomLLM sends POST /v1/agent/agents/{agent_id}/llm/custom/test. Check that the agent’s saved custom LLM works. Fish sends one streamed chat-completions turn to the endpoint saved in the draft’s llm.custom, using its base_url, model, API key and headers, with the draft’s system prompt, a fixed user message and the draft’s tools, and reports what came back. There is no request body. The test reads the draft, so a change saved with PATCH /v1/agent/agents/{agent_id}/config can be tested right away. Calls use the published version: publish once the test passes. To test a different endpoint, save it to llm.custom first. An agent with no custom LLM, or one saved without an API key, returns 422. Any request body field also returns 422. Problems with your endpoint (unreachable or blocked host, timeout, a non-2xx status, a reply that is not a server-sent-event stream) are not HTTP errors: the call returns 200 and error says what went wrong. To branch on the outcome, read type and reason: they use the same values as llm_endpoint_errors in the session detail, so an error found here is the one you would see on a call. error stays as a readable explanation. The test sends one turn and does not retry. Fish waits for the response headers for the endpoint’s llm.custom.response_timeout_ms, 10 seconds when it is not set. The first content then has up to 10 seconds more, and the test gives up at the sum of the two, 20 seconds by default. The test does not apply llm.fallback: with mode manual a call gives the endpoint llm.fallback.primary.ttft_timeout_ms to produce its first token, which can be shorter than what passes here. It reads at most 256 KB of the response and does not follow redirects. The API key and your custom headers are never written to logs or echoed back; where your endpoint’s reply quotes them, they are masked in error. Each team can make 30 of these calls per minute; the 31st within the same minute returns 429 and the count starts again the next minute.

### func (*AgentsService) Update
    
    
    func (s *AgentsService) Update(ctx context.Context, agentID string, params *AgentUpdatePayload, opts ...RequestOptions) (*Agent, error)
    

Update sends PATCH /v1/agent/agents/{agent_id}. Update agent-level fields (name, description, status, public access and session-override policy). Omitted fields keep their value. Conversation behavior — voice, prompt, recording and the rest — is draft configuration: use PATCH /v1/agent/agents/{agent_id}/config.

## type AgentsSessionsService

AgentsSessionsService is client.Agents.Sessions.
    
    
    type AgentsSessionsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsSessionsService) Create
    
    
    func (s *AgentsSessionsService) Create(ctx context.Context, params *AgentSessionCreatePayload, opts ...RequestOptions) (*AgentSessionToken, error)
    

Create sends POST /v1/agent/sessions. Start a conversation session with an agent and receive a join token for the session transport (currently LiveKit WebRTC). Authenticate with an API key to start sessions with any agent in your team; without credentials only agents published as public are reachable, and when the agent restricts origins the request Origin must match its allowed origins. This call only issues the join token. The conversation starts when a client (the web SDK or the widget) joins with it, so create a session when a user starts a call, one per call. A session that no client joins before expires_at ends as failed. overrides is the agent config this session runs instead of the published one, in the shape of PATCH /v1/agent/agents/{agent_id}/config with the same rules: each section sent is laid over the published config, and a field left out keeps the agent’s value. A session can override prompt, voice, asr, conversation, guardrails, context, llm and tools.system_tools. variables, analysis, webhooks, knowledge_base and the other tools fields are a 422: code that runs after the call reads them from the published version. Sending only prompt.first_message speaks it as a fixed opener, only prompt.first_message_prompt generates the opener. With an API key every section is open. Overriding llm.custom, llm.fallback or conversation.transfer_destinations also needs the agents:write scope, else 403. Without credentials only voice.voice_id and voice.speaking_language can be overridden, each while the agent’s overrides_allowed has voice_id or language, and record_audio and llm_extra_body are a 400. The flat fields from before (system_prompt, first_message*, voice_id, language) and the top-level timezone, record_audio and context are deprecated and still accepted. One of them sent with the section it belongs to is a 422. The session detail returns the overrides the session ran with. An agent whose voice.engine is live3 with voice.live3_fallback none answers 422 with reason: “live3_setup_unsupported” when live3 cannot run the session with its overrides applied: a language live3 does not speak, one of live3’s own voices with a language other than English, or a voice that is no Voice Library voice or clone of the workspace. mismatches lists each one as {reason, detail, message}. Nothing is started. When every concurrent line of your team is in use the answer is 429 with code: concurrency_limit_exceeded, a retry_after in seconds and a Retry-After header. The limit of a pay as you go team grows with its total top-ups, and burst admits sessions above it. When the session has no voice it can speak the answer is 422 with code: voice_unavailable: the agent’s voice was deleted from the Voice Library or taken down since it was saved, or overrides.voice.voice_id names a voice the agent’s workspace cannot use. Select another voice.

### func (*AgentsSessionsService) Delete
    
    
    func (s *AgentsSessionsService) Delete(ctx context.Context, params *AgentSessionDeletePayload, opts ...RequestOptions) (*AgentSessionDeleteResult, error)
    

Delete sends POST /v1/agent/sessions/delete. Delete sessions of your team together with their transcript, recording and post-call analysis. Send between 1 and 100 session IDs: one ID deletes one session, several delete a batch. Deletion cannot be undone. The call returns 200 with one result per ID, in results. Each result carries an outcome: deleted (also for a session deleted earlier), not_found (your team has no session with this ID), in_progress (the call, or the work that follows it, is still running: end the session first or try again shortly) or failed (the session was left unchanged, try again). One session that cannot be deleted does not stop the others. A deleted session stays in GET /v1/agent/sessions and in its total. The list and GET /v1/agent/sessions/{session_id} return it with conversation_status deleted and deleted_at set. It keeps session_id, agent_id, agent_name, status, source, direction, created_at and campaign, and every other field is null or empty. Its recording and an analysis rerun answer 410. A list filter on a field the deleted session no longer shows (conversation_status, end_reason, rejection_reason, caller_number, end_user_id, sip_call_id, call_sid) does not match it. Billing and usage records are kept: deleting a session does not change what the call cost.

### func (*AgentsSessionsService) End
    
    
    func (s *AgentsSessionsService) End(ctx context.Context, sessionID string, opts ...RequestOptions) error
    

End sends POST /v1/agent/sessions/{session_id}/end. Hang up a live session: the agent disconnects and the call terminates. The session record, transcript, and recording are retained and stay readable.

### func (*AgentsSessionsService) Get
    
    
    func (s *AgentsSessionsService) Get(ctx context.Context, sessionID string, params *SessionsGetParams, opts ...RequestOptions) (*AgentSession, error)
    

Get sends GET /v1/agent/sessions/{session_id}. Fetch one session’s full detail: status, timing, and the conversation timeline (transcript turns interleaved with tool calls, in order). Add include=turns for each turn’s latency; it is not returned by default.

### func (*AgentsSessionsService) GetRecording
    
    
    func (s *AgentsSessionsService) GetRecording(ctx context.Context, sessionID string, opts ...RequestOptions) (*AgentSessionRecording, error)
    

GetRecording sends GET /v1/agent/sessions/{session_id}/recording. Return time-limited download URLs for the session’s audio recording, one per speaker track (agent and user are recorded separately).

### func (*AgentsSessionsService) List
    
    
    func (s *AgentsSessionsService) List(ctx context.Context, params *SessionsListParams, opts ...RequestOptions) (*Page[AgentSessionSummary], error)
    

List sends GET /v1/agent/sessions. List your team’s sessions, newest first. Filter by agent, status, conversation status, end reason, rejection reason, caller number, SIP Call-ID, end user ID, call_sid, or creation time. Paginate with cursor (recommended; follow next_cursor while has_more is true) or with page for offset pagination with a total count. The two are mutually exclusive.

### func (*AgentsSessionsService) Listen
    
    
    func (s *AgentsSessionsService) Listen(ctx context.Context, sessionID string, opts ...RequestOptions) (*AgentSessionListenToken, error)
    

Listen sends POST /v1/agent/sessions/{session_id}/listen. Issue short-lived, hidden, subscribe-only LiveKit credentials to monitor an active phone or web session in real time. The observer cannot publish audio or data and is hidden from the caller and agent. Returns 409 if the session is not currently active.

### func (*AgentsSessionsService) RerunAnalysis
    
    
    func (s *AgentsSessionsService) RerunAnalysis(ctx context.Context, sessionID string, opts ...RequestOptions) (*AgentSessionAnalysisResult, error)
    

RerunAnalysis sends POST /v1/agent/sessions/{session_id}/analysis/rerun. Run the session’s post-call analysis again when the first run did not give you a usable result. There is no request body. Only an analysis that ended in error or skipped, one that finished on a transcript that was still incomplete, or one that is stuck can be rerun. An analysis is stuck when it has been queued for more than 5 minutes, or running for more than 15 minutes (its processing lease has expired). Any other analysis returns 409. A session whose content has been deleted under the data retention policy returns 410. A session with no analysis record returns 404 with Analysis not found. The rerun uses the analysis settings that were pinned when the session started, so changing the agent’s analysis settings afterwards does not change what a rerun produces. An analysis that completed on a full transcript is rejected with 409. The call returns 201 with the analysis as it stands right after it was queued: status is usually queued and the results are empty. The run finishes in the background, so poll GET /v1/agent/sessions/{session_id} and read its analysis for the outcome. A finished rerun sends the call.analyzed webhook again. Each team can make 30 of these calls per minute; the 31st within the same minute returns 429 and the count starts again the next minute.

## type AgentsTemplatesService

AgentsTemplatesService is client.Agents.Templates.
    
    
    type AgentsTemplatesService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsTemplatesService) Get
    
    
    func (s *AgentsTemplatesService) Get(ctx context.Context, key string, opts ...RequestOptions) (*AgentTemplate, error)
    

Get sends GET /v1/agent/templates/{key}. Read one published agent template in full: the fields to fill in, its text in every UI language it has, and for each conversation language the agent config and the simulation tests an agent made from it has. Nothing is chosen for the caller, no language is asked for. Each config is in the shape of the body of PATCH /v1/agent/agents/{agent_id}/config and holds only the settings the template sets. Settings that request does not take are not in it. A key that is not a template, or not published, is a 404.

### func (*AgentsTemplatesService) List
    
    
    func (s *AgentsTemplatesService) List(ctx context.Context, opts ...RequestOptions) (*Page[AgentTemplateSummary], error)
    

List sends GET /v1/agent/templates. List the agent templates the platform has published, ordered by their position in the console’s gallery, then by key. Templates are the same for every team. Each carries its name, description and tags in every UI language it has, and the conversation languages it has content in. Read one with GET /v1/agent/templates/{key} for the rest. Unlike the other lists, this one is not paginated: the templates are a small set the platform maintains, and the response has no cursor. Every published template is in templates.

## type AgentsTestsBatchesService

AgentsTestsBatchesService is client.Agents.Tests.Batches.
    
    
    type AgentsTestsBatchesService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsTestsBatchesService) Cancel
    
    
    func (s *AgentsTestsBatchesService) Cancel(ctx context.Context, agentID string, batchID string, opts ...RequestOptions) (*AgentTestBatch, error)
    

Cancel sends POST /v1/agent/agents/{agent_id}/test-batches/{batch_id}/cancel. Cancel the runs of a batch that have not started. Send no body. Runs in status queued end as cancelled, with the time of the cancel as their finished_at, and are not billed. Runs in progress are not interrupted. They finish with their result and are billed, and the batch turns completed once they have. The answer is the batch with its counts after the cancel and an empty runs. Cancelling a batch that has completed, or that has no queued run left, changes nothing and answers 200. Cancelled runs are counted in the batch’s cancelled, not in errors, so a gate on a batch’s counts has to look at cancelled as well. A batch that was cancelled before anything failed has failed and errors both 0.

### func (*AgentsTestsBatchesService) Create
    
    
    func (s *AgentsTestsBatchesService) Create(ctx context.Context, agentID string, params *TestsBatchesCreateParams, opts ...RequestOptions) (*AgentTestBatch, error)
    

Create sends POST /v1/agent/agents/{agent_id}/tests/run. Start a batch that runs the agent’s attached tests against its current draft, one run per test and repeat. Say which tests with one of all, test_ids and folder_id. all set to true runs every attached test, test_ids runs the listed tests, and folder_id runs the attached tests of one test folder. A request that names none of the three still runs every attached test. That form is deprecated, send all set to true instead. Which tests run is settled when the batch starts. A simulation test repeats simulation.repeat_count times, and a repeat_count in the body repeats every selected test that many times instead. A batch starts at most 1000 runs. Runs are queued and finish in the background, simulations take minutes. Poll GET /v1/agent/agents/{agent_id}/test-batches/{batch_id}?include_runs=false until completed is true, then gate on the batch’s counts. To require every run to pass, compare passed with run_count, or require failed, errors and cancelled all to be 0. A gate on pass_rate, which leaves out runs without a verdict, should also require cancelled to be 0. Stop a batch with POST /v1/agent/agents/{agent_id}/test-batches/{batch_id}/cancel. A name in the body names the batch in the run history, and PATCH /v1/agent/agents/{agent_id}/test-batches/{batch_id} changes it later. Each run that ends passed or failed is billed a platform fee per agent reply plus the LLM tokens it used. A next_reply or tool run is one reply, with the tokens of the agent and, on next_reply, of the judge. A simulation run bills every agent reply, with the tokens of the agent, the simulated user and the judge. error and cancelled runs are not billed. A batch returns 402 when the team has no available Agent credit and does not have an active, unsuspended contract or an Agent overdraft exemption. A folder_id that is not a folder, or that holds no test attached to the agent, is a 400.

### func (*AgentsTestsBatchesService) Get
    
    
    func (s *AgentsTestsBatchesService) Get(ctx context.Context, agentID string, batchID string, params *TestsBatchesGetParams, opts ...RequestOptions) (*AgentTestBatch, error)
    

Get sends GET /v1/agent/agents/{agent_id}/test-batches/{batch_id}. One batch with its counts by run status and, unless include_runs=false, its runs in full. status is running until every run has finished, then completed. run_count - queued - running runs have finished so far. Once it is completed, list the runs that did not pass with GET /v1/agent/test-runs?batch_id=<batch_id> and status=failed, status=error or status=cancelled.

### func (*AgentsTestsBatchesService) List
    
    
    func (s *AgentsTestsBatchesService) List(ctx context.Context, agentID string, params *TestsBatchesListParams, opts ...RequestOptions) (*Page[AgentTestBatchSummary], error)
    

List sends GET /v1/agent/agents/{agent_id}/test-batches. The agent’s test batches, newest first, with their counts by run status. Batches are ordered by their newest run. Two batches whose runs were created at the same time can come in either order of their created_at, which is the time of a batch’s first run. Paginate with cursor, following next_cursor while has_more is true.

### func (*AgentsTestsBatchesService) Update
    
    
    func (s *AgentsTestsBatchesService) Update(ctx context.Context, agentID string, batchID string, params *AgentTestBatchUpdatePayload, opts ...RequestOptions) (*AgentTestBatch, error)
    

Update sends PATCH /v1/agent/agents/{agent_id}/test-batches/{batch_id}. Name a batch, rename it, or remove its name with name set to null. The name is what the run history shows for the batch. Two batches can have the same name. A batch can be renamed while it runs and after it has completed, and a rename changes no run, no count and no charge. The answer is the batch with its current counts and an empty runs.

### func (*AgentsTestsBatchesService) Wait
    
    
    func (s *AgentsTestsBatchesService) Wait(ctx context.Context, agentID string, batchID string, opts ...RequestOptions) (*AgentTestBatch, error)
    

Wait waits until every run of a test batch has finished, and returns the batch with its counts and its runs. A completed batch is not a passed one: compare Passed with RunCount, and look at Failed, Errors and Cancelled.
    
    
    batch, err := client.Agents.Tests.Batches.Create(ctx, agentID, &fishaudio.TestsBatchesCreateParams{All: fishaudio.Value(true)})
    …
    batch, err = client.Agents.Tests.Batches.Wait(ctx, agentID, batch.BatchID)
    fmt.Printf("%d of %d passed\n", batch.Passed, batch.RunCount)
    

It reads the batch every 3 seconds. It stops at ctx’s deadline, or after 30 minutes when ctx has none, with a *BatchTimeoutError that holds the batch as last read. When the deadline comes before any read has answered, the error is that read’s timeout; errors.Is(err, context.DeadlineExceeded) is true for both. opts apply to each read, except that Wait sets include_runs itself. Wait is not an operation of the API: it is built on Get, as in the Python and TypeScript SDKs.

## type AgentsTestsFoldersService

AgentsTestsFoldersService is client.Agents.Tests.Folders.
    
    
    type AgentsTestsFoldersService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsTestsFoldersService) Create
    
    
    func (s *AgentsTestsFoldersService) Create(ctx context.Context, params *TestFolderPayload, opts ...RequestOptions) (*TestFolder, error)
    

Create sends POST /v1/agent/test-folders. Create a folder in the API key owner’s default workspace. Returns 409 if that workspace already has a folder with the same name (compared exactly, case-sensitive). Put tests in it by passing folder_id when you create or update them. A test is in one folder at most.

### func (*AgentsTestsFoldersService) Delete
    
    
    func (s *AgentsTestsFoldersService) Delete(ctx context.Context, folderID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/test-folders/{folder_id}. Delete a folder, empty or not. The tests inside it are not deleted. They are taken out of the folder (folder_id becomes null) and stay attached to their agents.

### func (*AgentsTestsFoldersService) List
    
    
    func (s *AgentsTestsFoldersService) List(ctx context.Context, params *TestsFoldersListParams, opts ...RequestOptions) (*Page[TestFolder], error)
    

List sends GET /v1/agent/test-folders. List your team’s test folders across all workspaces, newest first. A folder holds tests, one level deep, and is shared by every agent of its workspace. Folder names are unique per workspace, so two workspaces can each have a “Billing” folder. Tell them apart by workspace_id. Paginate with cursor (follow next_cursor while has_more is true) or with page for offset pagination with a total count. The two are mutually exclusive. To list the tests in a folder, call GET /v1/agent/tests?folder_id=<folder_id>, and pass include_total=true there for a count.

### func (*AgentsTestsFoldersService) Update
    
    
    func (s *AgentsTestsFoldersService) Update(ctx context.Context, folderID string, params *TestFolderPayload, opts ...RequestOptions) (*TestFolder, error)
    

Update sends PATCH /v1/agent/test-folders/{folder_id}. Rename a folder. The name must be free within the folder’s own workspace (409 otherwise). Renaming a folder to its current name succeeds.

## type AgentsTestsRunsService

AgentsTestsRunsService is client.Agents.Tests.Runs.
    
    
    type AgentsTestsRunsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsTestsRunsService) Get
    
    
    func (s *AgentsTestsRunsService) Get(ctx context.Context, runID string, opts ...RequestOptions) (*AgentTestRun, error)
    

Get sends GET /v1/agent/test-runs/{run_id}. Fetch one test run. Runs start queued and end passed, failed, error or cancelled. A simulation run takes minutes, so poll until it finishes. A cancelled run never started because its batch was cancelled first. It has no started_at, its finished_at is the time of the cancel, and it is not billed.

### func (*AgentsTestsRunsService) List
    
    
    func (s *AgentsTestsRunsService) List(ctx context.Context, params *TestsRunsListParams, opts ...RequestOptions) (*Page[AgentTestRunSummary], error)
    

List sends GET /v1/agent/test-runs. Your team’s test runs, newest first, filtered by agent, test, batch, status or test type. status takes one value, so status=error lists the runs that ended in an error and leaves out the cancelled ones. Items leave out the conversation and the judge’s output. Fetch one run with GET /v1/agent/test-runs/{run_id} for those. Paginate with cursor (follow next_cursor while has_more is true) or with page for offset pagination with a total count. The two are mutually exclusive.

## type AgentsTestsService

AgentsTestsService is client.Agents.Tests.
    
    
    type AgentsTestsService struct {
        Settings *AgentsTestsSettingsService
        Folders  *AgentsTestsFoldersService
        Batches  *AgentsTestsBatchesService
        Tools    *AgentsTestsToolsService
        Runs     *AgentsTestsRunsService
        // contains filtered or unexported fields
    }
    

### func (*AgentsTestsService) Attach
    
    
    func (s *AgentsTestsService) Attach(ctx context.Context, agentID string, testID string, opts ...RequestOptions) error
    

Attach sends PUT /v1/agent/agents/{agent_id}/tests/{test_id}. Attach a test to an agent so the agent’s test runs include it. Attaching an attached test does nothing. The agent and the test must be in the same workspace.

### func (*AgentsTestsService) Create
    
    
    func (s *AgentsTestsService) Create(ctx context.Context, params *AgentTestCreatePayload, opts ...RequestOptions) (*AgentTest, error)
    

Create sends POST /v1/agent/tests. Create a test: next_reply judges the agent’s next reply against an expectation, tool checks the tool the agent calls next, and simulation lets a simulated user hold a whole conversation that is scored against success conditions. Pass agent_ids to attach the test right away. channel sets the channel a next_reply or tool test plays. The body of GET /v1/agent/tests/{test_id} posts back as is, so tests can be exported and imported. Tool references use your workspace’s tool ids (list them with GET /v1/agent/agents/{agent_id}/test-tools), so an export imports cleanly within the same team and needs its tool ids remapped elsewhere. System tools go by their tool name, the same in every team. folder_id puts the test in a test folder of the workspace it is created in. An id that is no folder there, as in an export from another team, is ignored and the test is created outside any folder.

### func (*AgentsTestsService) Delete
    
    
    func (s *AgentsTestsService) Delete(ctx context.Context, testID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/tests/{test_id}. Delete a test and detach it from every agent. Its past runs stay readable.

### func (*AgentsTestsService) Detach
    
    
    func (s *AgentsTestsService) Detach(ctx context.Context, agentID string, testID string, opts ...RequestOptions) error
    

Detach sends DELETE /v1/agent/agents/{agent_id}/tests/{test_id}. Detach a test from an agent. The test itself stays in your library. Detaching a test that is not attached does nothing.

### func (*AgentsTestsService) Get
    
    
    func (s *AgentsTestsService) Get(ctx context.Context, testID string, opts ...RequestOptions) (*AgentTest, error)
    

Get sends GET /v1/agent/tests/{test_id}. Fetch one test’s full definition. The body is also the export format: post it to POST /v1/agent/tests to create a copy.

### func (*AgentsTestsService) List
    
    
    func (s *AgentsTestsService) List(ctx context.Context, params *TestsListParams, opts ...RequestOptions) (*Page[AgentTestSummary], error)
    

List sends GET /v1/agent/tests. List your team’s tests, newest first. Filter with agent_id to see the tests attached to one agent, and with folder_id to see the tests in one test folder. Tests outside any folder have a null folder_id. Paginate with cursor (follow next_cursor while has_more is true) or with page for offset pagination with a total count. The two are mutually exclusive.

### func (*AgentsTestsService) Update
    
    
    func (s *AgentsTestsService) Update(ctx context.Context, testID string, params *AgentTestUpdatePayload, opts ...RequestOptions) (*AgentTest, error)
    

Update sends PATCH /v1/agent/tests/{test_id}. Patch test fields. Omitted fields keep their value and null is rejected, except referenced_tool: null, which turns a tool test into a check that the agent calls no tool at all, and folder_id: null, which takes the test out of its folder. A request that only sends folder_id moves the test and leaves its updated_at. Attach and detach agents with PUT and DELETE /v1/agent/agents/{agent_id}/tests/{test_id}.

## type AgentsTestsSettingsService

AgentsTestsSettingsService is client.Agents.Tests.Settings.
    
    
    type AgentsTestsSettingsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsTestsSettingsService) Get
    
    
    func (s *AgentsTestsSettingsService) Get(ctx context.Context, params *TestsSettingsGetParams, opts ...RequestOptions) (*AgentTestSettings, error)
    

Get sends GET /v1/agent/test-settings. Get the Tests settings of a workspace, the defaults every test in it uses unless the test sets its own. judge judges the Single Turn and Simulation tests without a judge of their own.

### func (*AgentsTestsSettingsService) Update
    
    
    func (s *AgentsTestsSettingsService) Update(ctx context.Context, params *TestsSettingsUpdateParams, opts ...RequestOptions) (*AgentTestSettings, error)
    

Update sends PATCH /v1/agent/test-settings. Change the Tests settings of a workspace. Only the fields you send change. A test run picks its judge when it starts, so runs already started keep the judge they started with.

## type AgentsTestsToolsService

AgentsTestsToolsService is client.Agents.Tests.Tools.
    
    
    type AgentsTestsToolsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsTestsToolsService) List
    
    
    func (s *AgentsTestsToolsService) List(ctx context.Context, agentID string, opts ...RequestOptions) (*Page[AgentTestTool], error)
    

List sends GET /v1/agent/agents/{agent_id}/test-tools. The tools a test can reference for this agent, exactly what a conversation on its draft offers. Use these ids in a test’s tool mocks, assertions and referenced_tool, including integration tools such as google_calendar:create_event and the system tools the agent has turned on, such as _end_call. A system tool can be checked but never mocked.

## type AgentsToolsService

AgentsToolsService is client.Agents.Tools.
    
    
    type AgentsToolsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsToolsService) Create
    
    
    func (s *AgentsToolsService) Create(ctx context.Context, params *AgentToolCreatePayload, opts ...RequestOptions) (*AgentTool, error)
    

Create sends POST /v1/agent/tools. Create a workspace tool. tool_type: webhook calls your HTTP endpoint during conversations; tool_type: client is executed by your own frontend through the SDK (no URL). Describe the call with parameters (a JSON Schema object, checked at call time under parameter_mode: strict) or the older arguments list (every argument a required string, unchecked). Attach it to agents via the agent config’s tools.tool_ids. Credential headers (authorization_bearer / authorization_basic, and custom headers whose name looks like a credential, such as X-Api-Key or X-Webhook-Token) are write-only and read back as has_secret. Only what body_template, url and headers reference is sent to the endpoint. A non-GET tool with no body_template sends no body, so its parameters are lost unless the URL or headers use them; the response then lists them under warnings (as do Get Tool and Update Tool). The tool is still saved.

### func (*AgentsToolsService) Delete
    
    
    func (s *AgentsToolsService) Delete(ctx context.Context, toolID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/tools/{tool_id}. Delete a tool. Returns 409 while any agent’s draft configuration still references it — check GET /v1/agent/tools/{tool_id}/agents and detach it via the agent config first, so a delete can never silently change agent behavior.

### func (*AgentsToolsService) DeletePreviousSigningSecret
    
    
    func (s *AgentsToolsService) DeletePreviousSigningSecret(ctx context.Context, toolID string, opts ...RequestOptions) (*AgentWebhookToolSigningStatus, error)
    

DeletePreviousSigningSecret sends DELETE /v1/agent/tools/{tool_id}/signing-secret/previous. End a rotation window now. Only the current secret signs from the next session on.

### func (*AgentsToolsService) DeleteSigningSecret
    
    
    func (s *AgentsToolsService) DeleteSigningSecret(ctx context.Context, toolID string, opts ...RequestOptions) (*AgentWebhookToolSigningStatus, error)
    

DeleteSigningSecret sends DELETE /v1/agent/tools/{tool_id}/signing-secret. Stop signing this tool’s requests and delete its secrets.

### func (*AgentsToolsService) Get
    
    
    func (s *AgentsToolsService) Get(ctx context.Context, toolID string, opts ...RequestOptions) (*AgentTool, error)
    

Get sends GET /v1/agent/tools/{tool_id}. Fetch one tool’s full definition. Credential header values are never returned — each credential header (including a custom header whose name looks like a credential) reports has_secret instead.

### func (*AgentsToolsService) List
    
    
    func (s *AgentsToolsService) List(ctx context.Context, params *ToolsListParams, opts ...RequestOptions) (*Page[AgentToolSummary], error)
    

List sends GET /v1/agent/tools. List your team’s tools, newest first. Filter with agent_id to see one agent’s attached tools. Paginate with cursor (follow next_cursor while has_more is true) or with page for offset pagination with a total count — the two are mutually exclusive.

### func (*AgentsToolsService) ListAgents
    
    
    func (s *AgentsToolsService) ListAgents(ctx context.Context, toolID string, opts ...RequestOptions) (*Page[DependentAgent], error)
    

ListAgents sends GET /v1/agent/tools/{tool_id}/agents. Every agent whose draft configuration references this tool — the pre-flight check before a delete. Published versions keep executing their frozen tool snapshot, so only draft references block deletion.

### func (*AgentsToolsService) RotateSigningSecret
    
    
    func (s *AgentsToolsService) RotateSigningSecret(ctx context.Context, toolID string, params *AgentWebhookToolSigningSecretRotatePayload, opts ...RequestOptions) (*AgentToolSigningSecret, error)
    

RotateSigningSecret sends POST /v1/agent/tools/{tool_id}/signing-secret/rotate. Turn on request signing for a webhook tool, or replace its secret. The response returns the new secret once. The replaced secret keeps signing next to the new one for previous_secret_expires_in_seconds (default 24 hours), so you can deploy the new secret without dropping a request. Returns 409 while a previous secret is still active: revoke it first. The change reaches every agent using the tool at its next session, published versions included. Signed requests carry X-Fish-Webhook-Signature: t=<unix>,v1=<hex>, the same header and scheme as post-call webhooks. Each v1 is the hex HMAC-SHA256 of {t}.{body} with one secret, where body is the exact request body (empty for GET). Check every v1 entry: during a rotation window there are two, the new secret’s first. Reject a request whose t is more than 5 minutes off your clock.

### func (*AgentsToolsService) Test
    
    
    func (s *AgentsToolsService) Test(ctx context.Context, toolID string, params *ToolsTestParams, opts ...RequestOptions) (*AgentToolTestResult, error)
    

Test sends POST /v1/agent/tools/{tool_id}/test. Call a webhook tool’s endpoint once, the way an agent would during a conversation: the stored method, URL, headers (credentials included), body template and request signing are applied to arguments, and the response comes back in the result. {{name}} placeholders in the URL are filled in from arguments too, with each value URI-encoded as in JavaScript’s encodeURIComponent; a placeholder with no value becomes empty. The URL is checked again after that, so a host that is not allowed returns 400. **This is a real request to your endpoint and can have side effects**, such as creating a record. The body is optional; leaving it out is the same as sending {}. Unknown request fields return 422. Client tools have no server-side request and return 400, as does a URL or host that is not allowed or a header that does not render to a valid value. A failure to reach your endpoint is not an HTTP error: the call returns 200 and error says what went wrong. Each team can make 30 of these calls per minute; the 31st within the same minute returns 429 and the count starts again the next minute.

### func (*AgentsToolsService) Update
    
    
    func (s *AgentsToolsService) Update(ctx context.Context, toolID string, params *AgentToolUpdatePayload, opts ...RequestOptions) (*AgentTool, error)
    

Update sends PATCH /v1/agent/tools/{tool_id}. Patch tool fields; omitted fields keep their value (null is rejected — send an empty string to clear a text field). headers replaces the header list wholesale, and a header left out is deleted. To change one header, take the headers that Get Tool returned, change that one and send the whole list back: write-only headers (credentials) come back with value: null, and sending that null keeps the stored value, matched by name (case-insensitive) and kind. To replace a credential give its new value; to clear it send an empty string. Sending null for a header with no stored value of that name and kind returns 422, as does null on a header that is not write-only. Attached agents’ drafts pick up the change immediately; published versions stay frozen until re-published, except for credential values: a new authorization_bearer / authorization_basic value reaches published versions at their next session, as long as the header keeps its name and kind. Calls already in progress keep the value they started with.

## type AgentsVersionsService

AgentsVersionsService is client.Agents.Versions.
    
    
    type AgentsVersionsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsVersionsService) Get
    
    
    func (s *AgentsVersionsService) Get(ctx context.Context, agentID string, versionNumber int, opts ...RequestOptions) (*AgentVersion, error)
    

Get sends GET /v1/agent/agents/{agent_id}/versions/{version_number}. One published version with its full frozen configuration snapshot — including the current live version. Secrets inside the snapshot are redacted the same way as the draft config. The snapshot equals the draft it froze, except config.updated_at, which is the publish time.

### func (*AgentsVersionsService) List
    
    
    func (s *AgentsVersionsService) List(ctx context.Context, agentID string, params *VersionsListParams, opts ...RequestOptions) (*Page[AgentVersionSummary], error)
    

List sends GET /v1/agent/agents/{agent_id}/versions. The publish history, newest first. The version with is_live: true is what new sessions run; after a rollback it is not necessarily the highest version_number. Compare a version’s config_hash with the draft’s to detect unpublished changes. A version published before a change in how the hash is computed keeps the hash it froze with; a publish that finds the draft unchanged realigns the live version’s hash instead of creating an identical version. Superseded versions keep their frozen hash.

### func (*AgentsVersionsService) Rollback
    
    
    func (s *AgentsVersionsService) Rollback(ctx context.Context, agentID string, versionNumber int, params *VersionsRollbackParams, opts ...RequestOptions) (*AgentRollbackResult, error)
    

Rollback sends POST /v1/agent/agents/{agent_id}/versions/{version_number}/rollback. Make a published version the live one: the version new sessions run. The target can be older or newer than the current live version, so the same call switches back to the latest version after a rollback. Nothing is created and the draft is not touched: it keeps its current content, including unpublished edits (GET /config shows a config_hash different from the live version’s if they differ). Sessions in progress keep the version they started on; new sessions and incoming calls use the target at once. Agent-level settings (name, description, public access, allowed origins, overridable fields) and data retention are not part of a version and do not move. Publishing after a rollback publishes the draft: if it differs from the live version, a new version is created with the next version_number. The response is version (the live version, is_live: true), previous_version_number and changed. If the target is already live, nothing is written and changed is false. Every change is recorded: see List Deployments. The body is optional: - expected_live_version switches only while that is the live version number. Take it from List Agent Versions. Otherwise the call returns 409 with reason: “live_changed” and live_version_number. Nothing is written. - reason is stored on the deployment record. 409 with reason: “missing_references” means the target version uses something that no longer exists: a knowledge source’s pinned revision or an integration connection (deleted). A deleted knowledge source does not block the rollback: the version keeps using it until the next publish. missing lists each as {type, id}. Restore it or choose another version; the live version stays. 422 with reason: “live3_setup_unsupported” means the target version’s voice.engine is live3 with voice.live3_fallback none and live3 cannot run it: a language live3 does not speak, one of live3’s own voices with a language other than English, or a voice that is no longer a Voice Library voice or clone of the workspace. mismatches lists each one as {reason, detail, message}. The live version stays.

### func (*AgentsVersionsService) Update
    
    
    func (s *AgentsVersionsService) Update(ctx context.Context, agentID string, versionNumber int, params *AgentVersionUpdatePayload, opts ...RequestOptions) (*AgentVersionSummary, error)
    

Update sends PATCH /v1/agent/agents/{agent_id}/versions/{version_number}. Change the title and description of a published version, including the live one. Only the labels change: the frozen configuration and its config_hash stay as they were. An explicit null clears a label, an omitted field keeps its value, and {} changes nothing.

## type AgentsWhatsAppAccountsService

AgentsWhatsAppAccountsService is client.Agents.WhatsAppAccounts.
    
    
    type AgentsWhatsAppAccountsService struct {
        // contains filtered or unexported fields
    }
    

### func (*AgentsWhatsAppAccountsService) Create
    
    
    func (s *AgentsWhatsAppAccountsService) Create(ctx context.Context, params *WhatsAppAccountConnectPayload, opts ...RequestOptions) (*WhatsAppAccount, error)
    

Create sends POST /v1/agent/whatsapp-accounts. Connect one WhatsApp Business number through your own Meta app. The number and its account are created in your default workspace, and any agent_id you bind must live there too. Fish checks that the access token belongs to your app and carries both WhatsApp permissions, reads the number from Meta, subscribes your app to the WABA’s webhooks and turns calling on. If Meta refuses to turn calling on (for example before Business Verification), the number is still connected with calling_enabled: false and the reason in its status_detail. A second number of the same WABA joins the existing account and replaces its stored credentials with the ones you send. The response is the account with its numbers. To finish, enter its webhook_callback_url and webhook_verify_token in your Meta app’s WhatsApp webhook settings; once Meta has verified them, webhook_verified_at becomes non-null (poll GET /v1/agent/whatsapp-accounts/{account_id}). app_secret and access_token are write-only and never returned. Errors: 422 when the credentials are wrong (the app secret, a token that belongs to another app, a missing WhatsApp permission or an expired token; the message carries Meta’s reason, never the token); 409 when the number is already connected to the platform or the WABA is connected in another workspace; 403 with reason: phone_number_limit_reached when your team holds as many numbers as it may; 404 when agent_id is not an agent of your default workspace; 502 when Meta cannot be reached, times out or fails (also while it checks your credentials, so nothing is known about them: retry later), or refuses a later step. Nothing is stored on any of them.

### func (*AgentsWhatsAppAccountsService) Delete
    
    
    func (s *AgentsWhatsAppAccountsService) Delete(ctx context.Context, accountID string, opts ...RequestOptions) error
    

Delete sends DELETE /v1/agent/whatsapp-accounts/{account_id}. Disconnect a WhatsApp account: every number under it is released at once and the account is revoked (its WABA subscription is cancelled and both stored secrets are erased). This cannot be undone: to use the numbers again, connect them anew. The account and its numbers disappear from this API immediately. 404 for an account that does not exist, belongs to another team, or was already disconnected.

### func (*AgentsWhatsAppAccountsService) Get
    
    
    func (s *AgentsWhatsAppAccountsService) Get(ctx context.Context, accountID string, opts ...RequestOptions) (*WhatsAppAccount, error)
    

Get sends GET /v1/agent/whatsapp-accounts/{account_id}. Fetch one WhatsApp account with its connected numbers. Poll it after connecting to watch webhook_verified_at: it turns from null to a timestamp once Meta has verified the callback URL and verify token you entered in your Meta app’s webhook settings. 404 for an account that does not exist, belongs to another team, or was disconnected.

### func (*AgentsWhatsAppAccountsService) List
    
    
    func (s *AgentsWhatsAppAccountsService) List(ctx context.Context, opts ...RequestOptions) (*Page[WhatsAppAccount], error)
    

List sends GET /v1/agent/whatsapp-accounts. The WhatsApp accounts of your team across all its workspaces, newest first, each with its connected numbers. Disconnected accounts are not listed. The list is not paginated. webhook_callback_url is repeated at the top level and on every account.

## type BatchTimeoutError

BatchTimeoutError is a test batch still running when Wait stops waiting. The batch goes on running: call Wait again to keep waiting, or Agents.Tests.Batches.Cancel to drop the runs that have not started. errors.Is(err, context.DeadlineExceeded) is true.
    
    
    type BatchTimeoutError struct {
        // Batch is the batch as last read.
        Batch *AgentTestBatch
        // contains filtered or unexported fields
    }
    

### func (*BatchTimeoutError) Error
    
    
    func (e *BatchTimeoutError) Error() string
    

### func (*BatchTimeoutError) Is
    
    
    func (e *BatchTimeoutError) Is(target error) bool
    

Is reports whether target is context.DeadlineExceeded.

### func (*BatchTimeoutError) IsFishAudioError
    
    
    func (e *BatchTimeoutError) IsFishAudioError()
    

IsFishAudioError marks it as an error of the SDK.

### func (*BatchTimeoutError) Timeout
    
    
    func (e *BatchTimeoutError) Timeout() bool
    

Timeout reports true.

## type Opt

Opt is a field that may be absent, null or a value. The zero value is absent: in a request the field is not sent, and an update normally keeps what the API has. Value sends a value. Null sends null in a JSON body, and the API decides for each field what that does; a null query parameter is not sent. In a response, Get tells a value from an absent or null field, and IsNull and IsSet tell those two apart; the SDK never fills in a value the API did not send. The SDK leaves an absent Opt, or a nil *Opt, out of every request it builds. In RequestOptions.AdditionalBodyParams and in a map Body or Form of Client.Request, this holds for the top-level entries of the map only: a map or struct inside them is encoded by encoding/json, which writes an absent Opt as null. There, and in a struct of your own that you marshal with encoding/json, tag the field omitzero (Go 1.24 or later) to leave it out when absent: IsZero reports absent.
    
    
    type Opt[T any] struct {
        // contains filtered or unexported fields
    }
    

### func Null
    
    
    func Null[T any]() Opt[T]
    

Null returns an Opt that is sent as null.

### func Value
    
    
    func Value[T any](v T) Opt[T]
    

Value returns an Opt that holds v.

### func (Opt[T]) Format
    
    
    func (o Opt[T]) Format(f fmt.State, verb rune)
    

Format prints the value through fmt, so a struct of the Agent API inside is printed by its own Format method; a null Opt prints as null, and an absent one as <absent>.

### func (Opt[T]) Get
    
    
    func (o Opt[T]) Get() (T, bool)
    

Get returns the value and true, or the zero value and false when the field is absent or null.

### func (Opt[T]) IsNull
    
    
    func (o Opt[T]) IsNull() bool
    

IsNull reports whether the field is null.

### func (Opt[T]) IsSet
    
    
    func (o Opt[T]) IsSet() bool
    

IsSet reports whether the field is present, as a value or as null.

### func (Opt[T]) IsZero
    
    
    func (o Opt[T]) IsZero() bool
    

IsZero reports whether the field is absent, for the omitzero option of encoding/json.

### func (Opt[T]) MarshalJSON
    
    
    func (o Opt[T]) MarshalJSON() ([]byte, error)
    

MarshalJSON writes the value, or null for a null or absent Opt. A struct of the Agent API leaves an absent Opt out altogether. A nil slice or map given to Value is a value, written as [] or {}: send null with Null. A nil json.RawMessage is the exception: it is written as null, as encoding/json writes it.

### func (Opt[T]) Or
    
    
    func (o Opt[T]) Or(def T) T
    

Or returns the value, or def when the field is absent or null.

### func (*Opt[T]) UnmarshalJSON
    
    
    func (o *Opt[T]) UnmarshalJSON(data []byte) error
    

UnmarshalJSON reads null as null and anything else as the value. A value of another type than T leaves the Opt absent, without an error: the object’s RawJSON still has it, and the fields after it are still read.

## type Page

Page is one page of a list of the Agent API. Items holds this page’s items; Iter, NextPage and (with Go 1.23 or later) All go on to the pages after it, which are requested as they are needed.
    
    
    type Page[T any] struct {
        // Items are the items of this page. An item the API sent as null is
        // the zero value, and its RawJSON is "null".
        Items []T
        // HasMore is true when there are more pages.
        HasMore bool
        // NextCursor is the cursor of the next page; absent or null on the
        // last.
        NextCursor Opt[string]
        // Total is how many items there are on all pages, when the API counted
        // them.
        Total Opt[int]
        // contains filtered or unexported fields
    }
    

### func (*Page[T]) All
    
    
    func (p *Page[T]) All() iter.Seq2[T, error]
    

All returns the items of p and of the pages after it, for a range loop:
    
    
    for agent, err := range page.All() {
    	if err != nil { … }
    }
    

An error ends the loop after it is yielded. It fetches the later pages with the context given to the List call; use NextPage(ctx) for a context per page.

### func (Page[T]) Format
    
    
    func (p Page[T]) Format(f fmt.State, verb rune)
    

Format prints the exported fields, as fmt would, each item by its own Format method; never RawJSON, which may hold a credential an item has.

### func (*Page[T]) Iter
    
    
    func (p *Page[T]) Iter() *PageIter[T]
    

Iter returns an iterator over the items of p and of the pages after it. It fetches the later pages with the context given to the List call; use NextPage(ctx) for a context per page.

### func (Page[T]) LogValue
    
    
    func (p Page[T]) LogValue() slog.Value
    

LogValue gives log/slog the text %+v prints, each item by its own Format method; slog would otherwise write the items through MarshalJSON, with any credential an item has.

### func (*Page[T]) NextPage
    
    
    func (p *Page[T]) NextPage(ctx context.Context) (*Page[T], error)
    

NextPage returns the page after p, or nil and no error when p is the last. The list stops when HasMore is false, when there is no cursor, or when a cursor comes back that was asked for before.

### func (*Page[T]) RawJSON
    
    
    func (p *Page[T]) RawJSON() json.RawMessage
    

RawJSON returns the page as the API sent it, with every field.

## type PageIter

PageIter goes over the items of a list, page by page:
    
    
    it := page.Iter()
    for it.Next() {
    	agent := it.Current()
    }
    if err := it.Err(); err != nil { … }
    
    
    
    type PageIter[T any] struct {
        // contains filtered or unexported fields
    }
    

### func (*PageIter[T]) Current
    
    
    func (it *PageIter[T]) Current() T
    

Current returns the item Next moved to, or the zero value before the first Next and after Next returned false.

### func (*PageIter[T]) Err
    
    
    func (it *PageIter[T]) Err() error
    

Err returns the error that ended the iteration, if any.

### func (*PageIter[T]) Next
    
    
    func (it *PageIter[T]) Next() bool
    

Next moves to the next item and reports whether there is one. It returns false at the end of the list and after an error.

Was this page helpful?

YesNo

[Suggest edits](https://github.com/fishaudio/docs/edit/main/api-reference/sdk/go/agents.mdx)[Raise issue](https://github.com/fishaudio/docs/issues/new?title=Issue%20on%20docs&body=Path:%20/api-reference/sdk/go/agents)

[Client](https://docs.fish.audio/api-reference/sdk/go/client)[Agent types](https://docs.fish.audio/api-reference/sdk/go/agent-types)

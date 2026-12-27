# @llmpulse/sdk@1.134.0

A TypeScript SDK client for the api.llmpulse.ai API.

## Usage

First, install the SDK from npm.

```bash
npm install @llmpulse/sdk --save
```

Next, try it out.


```ts
import {
  Configuration,
  AIAgentTrafficApi,
} from '@llmpulse/sdk';
import type { CreateAgentTrafficExportRequest } from '@llmpulse/sdk';

async function example() {
  console.log("🚀 Testing @llmpulse/sdk SDK...");
  const config = new Configuration({ 
    // Configure HTTP bearer authorization: BearerAuth
    accessToken: "YOUR BEARER TOKEN",
  });
  const api = new AIAgentTrafficApi(config);

  const body = {
    // AgentTrafficExportCreateRequest
    agentTrafficExportCreateRequest: ...,
  } satisfies CreateAgentTrafficExportRequest;

  try {
    const data = await api.createAgentTrafficExport(body);
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}

// Run the test
example().catch(console.error);
```


## Documentation

### API Endpoints

All URIs are relative to *https://api.llmpulse.ai/api/v1*

| Class | Method | HTTP request | Description
| ----- | ------ | ------------ | -------------
*AIAgentTrafficApi* | [**createAgentTrafficExport**](docs/AIAgentTrafficApi.md#createagenttrafficexport) | **POST** /agent_traffic/exports | Create an Agent Analytics bulk export (Scale plan or above)
*AIAgentTrafficApi* | [**createUrlSegmentation**](docs/AIAgentTrafficApi.md#createurlsegmentation) | **POST** /url_segmentations | Create a Shared URL Segmentation (Scale plan or above)
*AIAgentTrafficApi* | [**deleteUrlSegmentation**](docs/AIAgentTrafficApi.md#deleteurlsegmentation) | **DELETE** /url_segmentations/{id} | Delete a Shared URL Segmentation (Scale plan or above)
*AIAgentTrafficApi* | [**getAgentTraffic**](docs/AIAgentTrafficApi.md#getagenttraffic) | **GET** /metrics/agent_traffic | AI bot crawler traffic (Scale plan or above)
*AIAgentTrafficApi* | [**getAgentTrafficDiagnostics**](docs/AIAgentTrafficApi.md#getagenttrafficdiagnostics) | **GET** /agent_traffic/diagnostics | Agent crawl diagnostics &amp; waste audit (Scale plan or above)
*AIAgentTrafficApi* | [**getAgentTrafficExport**](docs/AIAgentTrafficApi.md#getagenttrafficexport) | **GET** /agent_traffic/exports/{export_id} | Get an Agent Analytics export status &amp; download URL (Scale plan or above)
*AIAgentTrafficApi* | [**getAgentTrafficReferrals**](docs/AIAgentTrafficApi.md#getagenttrafficreferrals) | **GET** /agent_traffic/referrals | Crawl-to-Human-Referral Ratio by AI operator (Scale plan or above)
*AIAgentTrafficApi* | [**getAgentTrafficSegments**](docs/AIAgentTrafficApi.md#getagenttrafficsegments) | **GET** /agent_traffic/segments | Segmented AI bot &amp; crawler traffic (Scale plan or above)
*AIAgentTrafficApi* | [**getAiTraffic**](docs/AIAgentTrafficApi.md#getaitraffic) | **GET** /metrics/ai_traffic | AI referral traffic (Scale plan or above)
*AIAgentTrafficApi* | [**getWebAnalyticsSchema**](docs/AIAgentTrafficApi.md#getwebanalyticsschema) | **GET** /web_analytics/schema | Web analytics query format (Growth+)
*AIAgentTrafficApi* | [**listAgentBots**](docs/AIAgentTrafficApi.md#listagentbots) | **GET** /dimensions/agent_bots | AI bot catalog (Scale plan or above)
*AIAgentTrafficApi* | [**listAgentTrafficUrls**](docs/AIAgentTrafficApi.md#listagenttrafficurls) | **GET** /agent_traffic/urls | Per-URL AI bot &amp; crawler traffic (Scale plan or above)
*AIAgentTrafficApi* | [**listUrlSegmentations**](docs/AIAgentTrafficApi.md#listurlsegmentations) | **GET** /url_segmentations | List Shared URL Segmentations (Scale plan or above)
*AIAgentTrafficApi* | [**previewUrlSegmentation**](docs/AIAgentTrafficApi.md#previewurlsegmentation) | **POST** /url_segmentations/preview | Preview Shared URL Segmentation rules (Scale plan or above)
*AIAgentTrafficApi* | [**queryWebAnalytics**](docs/AIAgentTrafficApi.md#querywebanalyticsoperation) | **POST** /web_analytics/query | Live web analytics query (Growth+)
*AIAgentTrafficApi* | [**updateUrlSegmentation**](docs/AIAgentTrafficApi.md#updateurlsegmentation) | **PATCH** /url_segmentations/{id} | Update a Shared URL Segmentation (Scale plan or above)
*AIModelInsightsApi* | [**getAiModelInsightsSummary**](docs/AIModelInsightsApi.md#getaimodelinsightssummary) | **GET** /reports/ai_model_insights/summary | AI Model Insights summary
*AIModelInsightsApi* | [**getAiModelPositionDistribution**](docs/AIModelInsightsApi.md#getaimodelpositiondistribution) | **GET** /reports/ai_model_insights/position_distribution | Position distribution comparison
*AIModelInsightsApi* | [**getAiOverviewResults**](docs/AIModelInsightsApi.md#getaioverviewresults) | **GET** /reports/ai_model_insights/ai_overview_results | Google AI Overview result availability
*AIModelInsightsApi* | [**getCitationsPerAnswer**](docs/AIModelInsightsApi.md#getcitationsperanswer) | **GET** /reports/ai_model_insights/citations_per_answer | Citations per answer
*AIModelInsightsApi* | [**getDeclinedAnswers**](docs/AIModelInsightsApi.md#getdeclinedanswers) | **GET** /reports/ai_model_insights/declined_answers | Declined answers (decline rate)
*APIKeysApi* | [**createApiKey**](docs/APIKeysApi.md#createapikeyoperation) | **POST** /api_keys | Create an API key limited to projects
*APIKeysApi* | [**listApiKeys**](docs/APIKeysApi.md#listapikeys) | **GET** /api_keys | List API keys
*APIKeysApi* | [**revokeApiKey**](docs/APIKeysApi.md#revokeapikey) | **DELETE** /api_keys/{id} | Revoke an API key
*AccountApi* | [**getAccount**](docs/AccountApi.md#getaccount) | **GET** /account | Account plan, quota usage and rate limits
*AnnotationsApi* | [**createAnnotation**](docs/AnnotationsApi.md#createannotationoperation) | **POST** /annotations | Create a timeline annotation
*AnnotationsApi* | [**deleteAnnotation**](docs/AnnotationsApi.md#deleteannotation) | **DELETE** /annotations/{id} | Delete a timeline annotation
*AnnotationsApi* | [**listAnnotations**](docs/AnnotationsApi.md#listannotations) | **GET** /annotations | List timeline annotations
*AnnotationsApi* | [**updateAnnotation**](docs/AnnotationsApi.md#updateannotationoperation) | **PATCH** /annotations/{id} | Update a timeline annotation
*AnswersApi* | [**getAnswer**](docs/AnswersApi.md#getanswer) | **GET** /answers/{id} | Get one AI response
*AnswersApi* | [**listAnswers**](docs/AnswersApi.md#listanswers) | **GET** /answers | List AI responses
*BingWebmasterToolsApi* | [**getBingWebmasterPages**](docs/BingWebmasterToolsApi.md#getbingwebmasterpages) | **GET** /bing_webmaster/pages | Top Bing Webmaster Tools pages (Growth+)
*BingWebmasterToolsApi* | [**getBingWebmasterQueries**](docs/BingWebmasterToolsApi.md#getbingwebmasterqueries) | **GET** /bing_webmaster/queries | Top Bing Webmaster Tools queries (Growth+)
*BingWebmasterToolsApi* | [**getBingWebmasterSummary**](docs/BingWebmasterToolsApi.md#getbingwebmastersummary) | **GET** /bing_webmaster/summary | Bing Webmaster Tools summary (Growth+)
*BingWebmasterToolsApi* | [**getBingWebmasterTimeseries**](docs/BingWebmasterToolsApi.md#getbingwebmastertimeseries) | **GET** /bing_webmaster/timeseries | Bing Webmaster Tools time series (Growth+)
*CollectionsTagsApi* | [**assignPromptTags**](docs/CollectionsTagsApi.md#assignprompttagsoperation) | **POST** /prompts/assign_tags | Bulk-attach tags to prompts
*CollectionsTagsApi* | [**createCollection**](docs/CollectionsTagsApi.md#createcollectionoperation) | **POST** /collections | Create a tag
*CollectionsTagsApi* | [**deleteCollection**](docs/CollectionsTagsApi.md#deletecollection) | **DELETE** /collections/{id} | Delete a tag
*CollectionsTagsApi* | [**listCollections**](docs/CollectionsTagsApi.md#listcollections) | **GET** /dimensions/collections | List tags/collections
*CollectionsTagsApi* | [**listTags**](docs/CollectionsTagsApi.md#listtags) | **GET** /dimensions/tags | List tags (alias for /collections)
*CollectionsTagsApi* | [**removePromptTags**](docs/CollectionsTagsApi.md#removeprompttagsoperation) | **POST** /prompts/remove_tags | Bulk-detach tags from prompts
*CollectionsTagsApi* | [**updateCollection**](docs/CollectionsTagsApi.md#updatecollectionoperation) | **PATCH** /collections/{id} | Update a tag
*CompetitorsApi* | [**createCompetitor**](docs/CompetitorsApi.md#createcompetitoroperation) | **POST** /competitors | Add a competitor
*CompetitorsApi* | [**deleteCompetitor**](docs/CompetitorsApi.md#deletecompetitor) | **DELETE** /competitors/{id} | Delete a competitor
*CompetitorsApi* | [**getCompetitorDetails**](docs/CompetitorsApi.md#getcompetitordetails) | **GET** /dimensions/competitors/{id} | Competitor details
*CompetitorsApi* | [**listCompetitorContent**](docs/CompetitorsApi.md#listcompetitorcontent) | **GET** /competitors/content | List newly published competitor pages
*CompetitorsApi* | [**listCompetitorSuggestions**](docs/CompetitorsApi.md#listcompetitorsuggestions) | **GET** /competitors/suggestions | List competitor suggestions
*CompetitorsApi* | [**listCompetitors**](docs/CompetitorsApi.md#listcompetitors) | **GET** /dimensions/competitors | List competitors
*CompetitorsApi* | [**updateCompetitor**](docs/CompetitorsApi.md#updatecompetitoroperation) | **PATCH** /competitors/{id} | Update a competitor
*CustomReportsApi* | [**getCustomReport**](docs/CustomReportsApi.md#getcustomreport) | **GET** /custom_reports/{id} | Get a custom report with its widget data
*CustomReportsApi* | [**listCustomReports**](docs/CustomReportsApi.md#listcustomreports) | **GET** /custom_reports | List custom reports
*CustomReportsApi* | [**sendCustomReport**](docs/CustomReportsApi.md#sendcustomreportoperation) | **POST** /custom_reports/{id}/send | Send a custom report now
*FactCheckApi* | [**getFactCheckFinding**](docs/FactCheckApi.md#getfactcheckfinding) | **GET** /fact_check/findings/{id} | Get a Fact Check finding (Scale plan or above)
*FactCheckApi* | [**getFactCheckSummary**](docs/FactCheckApi.md#getfactchecksummary) | **GET** /fact_check/summary | Fact Check summary (Scale plan or above)
*FactCheckApi* | [**launchFactCheck**](docs/FactCheckApi.md#launchfactcheck) | **POST** /fact_check/runs | Launch a Fact Check run (Scale plan or above)
*FactCheckApi* | [**listFactCheckFacts**](docs/FactCheckApi.md#listfactcheckfacts) | **GET** /fact_check/facts | List Fact Check facts (Scale plan or above)
*FactCheckApi* | [**listFactCheckFindings**](docs/FactCheckApi.md#listfactcheckfindings) | **GET** /fact_check/findings | List Fact Check findings (Scale plan or above)
*FactCheckApi* | [**listFactCheckRuns**](docs/FactCheckApi.md#listfactcheckruns) | **GET** /fact_check/runs | List Fact Check runs (Scale plan or above)
*FactCheckApi* | [**listFactCheckSheets**](docs/FactCheckApi.md#listfactchecksheets) | **GET** /fact_check/sheets | List Fact Check fact sheets (Scale plan or above)
*GEOAuditsApi* | [**checkUrlReadiness**](docs/GEOAuditsApi.md#checkurlreadiness) | **POST** /agent_readiness/check_url | Check a URL for Agent Readiness
*GEOAuditsApi* | [**compareGeoAuditRuns**](docs/GEOAuditsApi.md#comparegeoauditruns) | **GET** /geo_audits/{id}/comparison | Compare two GEO audit runs
*GEOAuditsApi* | [**createGeoAudits**](docs/GEOAuditsApi.md#creategeoaudits) | **POST** /geo_audits | Create GEO audits
*GEOAuditsApi* | [**deleteGeoAudit**](docs/GEOAuditsApi.md#deletegeoaudit) | **DELETE** /geo_audits/{id} | Delete (archive) a GEO audit
*GEOAuditsApi* | [**getAgentReadiness**](docs/GEOAuditsApi.md#getagentreadiness) | **GET** /agent_readiness | Get Agent Readiness snapshot
*GEOAuditsApi* | [**getAgentSimulation**](docs/GEOAuditsApi.md#getagentsimulation) | **GET** /agent_simulations/{id} | Get an Agent Simulation run and trace
*GEOAuditsApi* | [**getGeoAudit**](docs/GEOAuditsApi.md#getgeoaudit) | **GET** /geo_audits/{id} | Get a GEO audit
*GEOAuditsApi* | [**getGeoAuditRun**](docs/GEOAuditsApi.md#getgeoauditrun) | **GET** /geo_audits/{geo_audit_id}/runs/{sequence} | Get a GEO audit run
*GEOAuditsApi* | [**listAgentReadinessPages**](docs/GEOAuditsApi.md#listagentreadinesspages) | **GET** /agent_readiness/pages | List Agent Readiness page checks
*GEOAuditsApi* | [**listAgentSimulations**](docs/GEOAuditsApi.md#listagentsimulations) | **GET** /agent_simulations | List Agent Simulation runs
*GEOAuditsApi* | [**listGeoAlerts**](docs/GEOAuditsApi.md#listgeoalerts) | **GET** /geo_alerts | List GEO audit alerts
*GEOAuditsApi* | [**listGeoAuditFindings**](docs/GEOAuditsApi.md#listgeoauditfindings) | **GET** /geo_audits/{geo_audit_id}/runs/{sequence}/findings | List the findings of a GEO audit run
*GEOAuditsApi* | [**listGeoAuditIssues**](docs/GEOAuditsApi.md#listgeoauditissues) | **GET** /geo_audits/{geo_audit_id}/issues | List the issues of a GEO audit
*GEOAuditsApi* | [**listGeoAuditRuns**](docs/GEOAuditsApi.md#listgeoauditruns) | **GET** /geo_audits/{geo_audit_id}/runs | List the runs of a GEO audit
*GEOAuditsApi* | [**listGeoAudits**](docs/GEOAuditsApi.md#listgeoaudits) | **GET** /geo_audits | List GEO audits
*GEOAuditsApi* | [**runAgentReadiness**](docs/GEOAuditsApi.md#runagentreadiness) | **POST** /agent_readiness/scan | Run Agent Readiness scan
*GEOAuditsApi* | [**runAgentSimulation**](docs/GEOAuditsApi.md#runagentsimulation) | **POST** /agent_simulations | Launch an Agent Simulation run
*GEOAuditsApi* | [**runGeoAudit**](docs/GEOAuditsApi.md#rungeoaudit) | **POST** /geo_audits/{geo_audit_id}/runs | Run a GEO audit now
*GEOAuditsApi* | [**updateGeoAudit**](docs/GEOAuditsApi.md#updategeoaudit) | **PATCH** /geo_audits/{id} | Update a GEO audit
*GEOAuditsApi* | [**updateGeoAuditIssue**](docs/GEOAuditsApi.md#updategeoauditissue) | **PATCH** /geo_audits/{geo_audit_id}/issues/{id} | Accept or reopen a GEO audit issue
*GEOWriterApi* | [**createIntelligenceTask**](docs/GEOWriterApi.md#createintelligencetask) | **POST** /intelligence_tasks | Create a GEO Writer task
*GEOWriterApi* | [**deleteIntelligenceTask**](docs/GEOWriterApi.md#deleteintelligencetask) | **DELETE** /intelligence_tasks/{id} | Delete a GEO Writer task
*GEOWriterApi* | [**getCmsContent**](docs/GEOWriterApi.md#getcmscontent) | **GET** /cms/content/{id} | Get one post or page of the connected WordPress site
*GEOWriterApi* | [**getIntelligenceTask**](docs/GEOWriterApi.md#getintelligencetask) | **GET** /intelligence_tasks/{id} | Get a GEO Writer task
*GEOWriterApi* | [**getIntelligenceTaskDocument**](docs/GEOWriterApi.md#getintelligencetaskdocument) | **GET** /intelligence_tasks/{id}/document | Get the document of a GEO Writer task to edit it
*GEOWriterApi* | [**listCmsContent**](docs/GEOWriterApi.md#listcmscontent) | **GET** /cms/content | List the posts or pages of the connected WordPress site
*GEOWriterApi* | [**listIntelligenceTasks**](docs/GEOWriterApi.md#listintelligencetasks) | **GET** /intelligence_tasks | List GEO Writer tasks
*GEOWriterApi* | [**regenerateIntelligenceTask**](docs/GEOWriterApi.md#regenerateintelligencetask) | **POST** /intelligence_tasks/{id}/regenerate | Regenerate a GEO Writer task
*GEOWriterApi* | [**revertIntelligenceTaskContent**](docs/GEOWriterApi.md#revertintelligencetaskcontent) | **POST** /intelligence_tasks/{id}/revert | Revert GEO Writer task content
*GEOWriterApi* | [**sendIntelligenceTaskToCms**](docs/GEOWriterApi.md#sendintelligencetasktocms) | **POST** /intelligence_tasks/{id}/send_to_cms | Send a GEO Writer task to WordPress as a draft
*GEOWriterApi* | [**updateIntelligenceTaskContent**](docs/GEOWriterApi.md#updateintelligencetaskcontent) | **PATCH** /intelligence_tasks/{id} | Edit, rename, publish or archive a GEO Writer task
*GEOWriterApi* | [**updateIntelligenceTaskDocument**](docs/GEOWriterApi.md#updateintelligencetaskdocument) | **PATCH** /intelligence_tasks/{id}/document | Edit the document of a GEO Writer task
*HealthApi* | [**ping**](docs/HealthApi.md#ping) | **GET** /ping | Health check
*LocationsApi* | [**createLocation**](docs/LocationsApi.md#createlocation) | **POST** /locations | Create a location
*LocationsApi* | [**deleteLocation**](docs/LocationsApi.md#deletelocation) | **DELETE** /locations/{id} | Delete a location
*LocationsApi* | [**findLocation**](docs/LocationsApi.md#findlocation) | **GET** /locations/lookup | Look up candidate locations
*LocationsApi* | [**listLocations**](docs/LocationsApi.md#listlocations) | **GET** /dimensions/locations | List locations
*LocationsApi* | [**updateLocation**](docs/LocationsApi.md#updatelocation) | **PATCH** /locations/{id} | Rename a location
*MentionsCitationsApi* | [**listAllCitations**](docs/MentionsCitationsApi.md#listallcitations) | **GET** /dimensions/all_citations | List all citations (brand + competitor)
*MentionsCitationsApi* | [**listAllMentions**](docs/MentionsCitationsApi.md#listallmentions) | **GET** /dimensions/all_mentions | List all mentions (brand + competitor)
*MentionsCitationsApi* | [**listCitations**](docs/MentionsCitationsApi.md#listcitations) | **GET** /dimensions/citations | List brand citations
*MentionsCitationsApi* | [**listCompetitorCitations**](docs/MentionsCitationsApi.md#listcompetitorcitations) | **GET** /dimensions/competitor_citations | List competitor citations
*MentionsCitationsApi* | [**listCompetitorMentions**](docs/MentionsCitationsApi.md#listcompetitormentions) | **GET** /dimensions/competitor_mentions | List competitor mentions
*MentionsCitationsApi* | [**listMentions**](docs/MentionsCitationsApi.md#listmentions) | **GET** /dimensions/mentions | List brand mentions
*MetricsApi* | [**getLocationMetrics**](docs/MetricsApi.md#getlocationmetrics) | **GET** /metrics/locations | Per-location visibility metrics
*MetricsApi* | [**getPromptSummary**](docs/MetricsApi.md#getpromptsummary) | **GET** /metrics/prompt_summary | Per-prompt metrics summary
*MetricsApi* | [**getShareOfVoice**](docs/MetricsApi.md#getshareofvoice) | **GET** /metrics/sov | Share of Voice
*MetricsApi* | [**getSummary**](docs/MetricsApi.md#getsummary) | **GET** /metrics/summary | Aggregated metrics summary
*MetricsApi* | [**getTimeseries**](docs/MetricsApi.md#gettimeseries) | **GET** /metrics/timeseries | Time-series metrics
*MetricsApi* | [**getTopSources**](docs/MetricsApi.md#gettopsources) | **GET** /metrics/top_sources | Top cited sources
*OnDemandAPIApi* | [**createOnDemandBatch**](docs/OnDemandAPIApi.md#createondemandbatchoperation) | **POST** /on_demand/batches | Create an On-Demand batch
*OnDemandAPIApi* | [**getOnDemandBatch**](docs/OnDemandAPIApi.md#getondemandbatch) | **GET** /on_demand/batches/{id} | Get an On-Demand batch
*OnDemandAPIApi* | [**getOnDemandBatchResults**](docs/OnDemandAPIApi.md#getondemandbatchresults) | **GET** /on_demand/batches/{id}/results | Get On-Demand batch results
*OnDemandAPIApi* | [**getOnDemandCredits**](docs/OnDemandAPIApi.md#getondemandcredits) | **GET** /on_demand/credits | Get On-Demand credit balance and model catalog
*OnDemandAPIApi* | [**listOnDemandBatches**](docs/OnDemandAPIApi.md#listondemandbatches) | **GET** /on_demand/batches | List On-Demand batches
*OwnedMediaCommunitiesApi* | [**getOwnedMediaProfiles**](docs/OwnedMediaCommunitiesApi.md#getownedmediaprofiles) | **GET** /projects/{id}/owned_media | Get a project\&#39;s owned-media profiles
*OwnedMediaCommunitiesApi* | [**getOwnedMediaSummary**](docs/OwnedMediaCommunitiesApi.md#getownedmediasummary) | **GET** /dimensions/owned_media/summary | Get an owned-media summary
*OwnedMediaCommunitiesApi* | [**listOwnedMedia**](docs/OwnedMediaCommunitiesApi.md#listownedmedia) | **GET** /dimensions/owned_media | List owned-media citations
*OwnedMediaCommunitiesApi* | [**listOwnedMediaCitingPrompts**](docs/OwnedMediaCommunitiesApi.md#listownedmediacitingprompts) | **GET** /dimensions/owned_media/citing_prompts | List the answers citing an owned-media item
*OwnedMediaCommunitiesApi* | [**listRedditCitations**](docs/OwnedMediaCommunitiesApi.md#listredditcitations) | **GET** /dimensions/reddit | List cited Reddit content
*OwnedMediaCommunitiesApi* | [**updateOwnedMediaProfiles**](docs/OwnedMediaCommunitiesApi.md#updateownedmediaprofilesoperation) | **PATCH** /projects/{id}/owned_media | Update a project\&#39;s owned-media profiles
*ProjectsApi* | [**createProject**](docs/ProjectsApi.md#createproject) | **POST** /projects | Create a project (fast mode)
*ProjectsApi* | [**createProjectDraft**](docs/ProjectsApi.md#createprojectdraftoperation) | **POST** /project_drafts | Start a project draft (wizard step 1)
*ProjectsApi* | [**deleteProject**](docs/ProjectsApi.md#deleteproject) | **DELETE** /projects/{id} | Delete a project
*ProjectsApi* | [**finalizeProjectDraft**](docs/ProjectsApi.md#finalizeprojectdraftoperation) | **POST** /project_drafts/{id}/finalize | Finalize a draft into a real project
*ProjectsApi* | [**getProjectDetails**](docs/ProjectsApi.md#getprojectdetails) | **GET** /dimensions/projects/{id} | Project details
*ProjectsApi* | [**getProjectDraft**](docs/ProjectsApi.md#getprojectdraft) | **GET** /project_drafts/{id} | Read a project draft
*ProjectsApi* | [**listLocales**](docs/ProjectsApi.md#listlocales) | **GET** /dimensions/locales | List locales with data
*ProjectsApi* | [**listModels**](docs/ProjectsApi.md#listmodels) | **GET** /dimensions/models | List models with data
*ProjectsApi* | [**listProjects**](docs/ProjectsApi.md#listprojects) | **GET** /dimensions/projects | List projects
*ProjectsApi* | [**updateProject**](docs/ProjectsApi.md#updateprojectoperation) | **PATCH** /projects/{id} | Update a project profile (Brand Book)
*ProjectsApi* | [**updateProjectDraft**](docs/ProjectsApi.md#updateprojectdraftoperation) | **PATCH** /project_drafts/{id} | Submit a wizard step
*PromptsApi* | [**acceptSuggestedPrompts**](docs/PromptsApi.md#acceptsuggestedprompts) | **POST** /suggested_prompts/accept | Accept suggested prompts
*PromptsApi* | [**createPromptGeneration**](docs/PromptsApi.md#createpromptgeneration) | **POST** /prompt_generations | Generate prompt suggestions
*PromptsApi* | [**createPrompts**](docs/PromptsApi.md#createprompts) | **POST** /prompts | Bulk-create prompts
*PromptsApi* | [**deletePrompt**](docs/PromptsApi.md#deleteprompt) | **DELETE** /prompts/{id} | Delete a prompt
*PromptsApi* | [**getPromptGeneration**](docs/PromptsApi.md#getpromptgeneration) | **GET** /prompt_generations/{id} | Get a prompt generation run
*PromptsApi* | [**importPrompts**](docs/PromptsApi.md#importprompts) | **POST** /prompts/import | Import prompts
*PromptsApi* | [**listPromptExecutions**](docs/PromptsApi.md#listpromptexecutions) | **GET** /dimensions/prompt_executions | List prompt executions
*PromptsApi* | [**listPrompts**](docs/PromptsApi.md#listprompts) | **GET** /dimensions/prompts | List prompts
*PromptsApi* | [**listQueryFanOuts**](docs/PromptsApi.md#listqueryfanouts) | **GET** /dimensions/query_fan_outs | List query fan-out
*PromptsApi* | [**listSuggestedPrompts**](docs/PromptsApi.md#listsuggestedprompts) | **GET** /suggested_prompts | List suggested prompts
*PromptsApi* | [**rejectSuggestedPrompts**](docs/PromptsApi.md#rejectsuggestedprompts) | **POST** /suggested_prompts/reject | Reject suggested prompts
*PromptsApi* | [**updatePrompt**](docs/PromptsApi.md#updatepromptoperation) | **PATCH** /prompts/{id} | Edit a prompt\&#39;s categorization
*RecommendationsApi* | [**getRecommendation**](docs/RecommendationsApi.md#getrecommendation) | **GET** /recommendations/{id} | Get recommendation run with items
*RecommendationsApi* | [**launchRecommendations**](docs/RecommendationsApi.md#launchrecommendationsoperation) | **POST** /recommendations | Launch a recommendations generation
*RecommendationsApi* | [**listRecommendations**](docs/RecommendationsApi.md#listrecommendations) | **GET** /recommendations | List recommendation runs
*RecommendationsApi* | [**updateRecommendationItem**](docs/RecommendationsApi.md#updaterecommendationitemoperation) | **PATCH** /recommendations/{id}/items/{item_id} | Complete, archive or restore a recommendation item
*ReputationStudiesApi* | [**createReputationReport**](docs/ReputationStudiesApi.md#createreputationreportoperation) | **POST** /reputation/reports | Start a reputation report
*ReputationStudiesApi* | [**getReputationReport**](docs/ReputationStudiesApi.md#getreputationreport) | **GET** /reputation/reports/{id} | Get reputation report scores
*ReputationStudiesApi* | [**getStudy**](docs/ReputationStudiesApi.md#getstudy) | **GET** /studies/{id} | Get a custom AI study
*ReputationStudiesApi* | [**getStudyReport**](docs/ReputationStudiesApi.md#getstudyreport) | **GET** /studies/{id}/reports/{report_id} | Get custom study report scores
*ReputationStudiesApi* | [**listReputationReports**](docs/ReputationStudiesApi.md#listreputationreports) | **GET** /reputation/reports | List reputation reports
*ReputationStudiesApi* | [**listStudies**](docs/ReputationStudiesApi.md#liststudies) | **GET** /studies | List custom AI studies
*SearchConsoleApi* | [**getSearchConsoleAiComparison**](docs/SearchConsoleApi.md#getsearchconsoleaicomparison) | **GET** /search_console/ai_comparison | Search Console Generative AI vs Classic comparison (Growth+)
*SearchConsoleApi* | [**getSearchConsoleAiVisibilityGaps**](docs/SearchConsoleApi.md#getsearchconsoleaivisibilitygaps) | **GET** /search_console/ai_visibility_gaps | Search Console queries vs AI tracking (Growth+)
*SearchConsoleApi* | [**getSearchConsoleBingComparison**](docs/SearchConsoleApi.md#getsearchconsolebingcomparison) | **GET** /search_console/bing_comparison | Google vs Bing comparison (Growth+)
*SearchConsoleApi* | [**getSearchConsoleBrandSplit**](docs/SearchConsoleApi.md#getsearchconsolebrandsplit) | **GET** /search_console/brand_split | Search Console branded vs non-branded split (Growth+)
*SearchConsoleApi* | [**getSearchConsoleCannibalization**](docs/SearchConsoleApi.md#getsearchconsolecannibalization) | **GET** /search_console/cannibalization | Search Console keyword cannibalization (Growth+)
*SearchConsoleApi* | [**getSearchConsoleDecay**](docs/SearchConsoleApi.md#getsearchconsoledecay) | **GET** /search_console/decay | Search Console content decay (Growth+)
*SearchConsoleApi* | [**getSearchConsoleOpportunities**](docs/SearchConsoleApi.md#getsearchconsoleopportunities) | **GET** /search_console/opportunities | Search Console ranking opportunities (Growth+)
*SearchConsoleApi* | [**getSearchConsolePages**](docs/SearchConsoleApi.md#getsearchconsolepages) | **GET** /search_console/pages | Top Search Console pages (Growth+)
*SearchConsoleApi* | [**getSearchConsoleQueries**](docs/SearchConsoleApi.md#getsearchconsolequeries) | **GET** /search_console/queries | Top Search Console queries (Growth+)
*SearchConsoleApi* | [**getSearchConsoleRows**](docs/SearchConsoleApi.md#getsearchconsolerows) | **GET** /search_console/rows | Search Console rows by several dimensions (Growth+)
*SearchConsoleApi* | [**getSearchConsoleSchema**](docs/SearchConsoleApi.md#getsearchconsoleschema) | **GET** /search_console/schema | Search Console live query format (Growth+)
*SearchConsoleApi* | [**getSearchConsoleSummary**](docs/SearchConsoleApi.md#getsearchconsolesummary) | **GET** /search_console/summary | Search Console summary (Growth+)
*SearchConsoleApi* | [**getSearchConsoleTimeseries**](docs/SearchConsoleApi.md#getsearchconsoletimeseries) | **GET** /search_console/timeseries | Search Console time series (Growth+)
*SearchConsoleApi* | [**listSearchConsoleProperties**](docs/SearchConsoleApi.md#listsearchconsoleproperties) | **GET** /search_console/properties | List Search Console properties (Growth+)
*SearchConsoleApi* | [**querySearchConsole**](docs/SearchConsoleApi.md#querysearchconsoleoperation) | **POST** /search_console/query | Live native Search Console query (Growth+)
*SentimentsApi* | [**getSentimentTags**](docs/SentimentsApi.md#getsentimenttags) | **GET** /reports/sentiment/tags | Sentiment by tag (Growth plan or above)
*SentimentsApi* | [**getSentimentTopics**](docs/SentimentsApi.md#getsentimenttopics) | **GET** /reports/sentiment/topics | Sentiment by topic (Growth plan or above)
*SentimentsApi* | [**listSentimentCategories**](docs/SentimentsApi.md#listsentimentcategories) | **GET** /dimensions/sentiments | List sentiment categories (Growth plan or above)
*SentimentsApi* | [**listSentimentRecords**](docs/SentimentsApi.md#listsentimentrecords) | **GET** /sentiments | List sentiment records (Growth plan or above)
*ShoppingAdsApi* | [**listAds**](docs/ShoppingAdsApi.md#listads) | **GET** /dimensions/ads | List AI ad placements
*ShoppingAdsApi* | [**listLocalBusinesses**](docs/ShoppingAdsApi.md#listlocalbusinesses) | **GET** /dimensions/local_businesses | List local businesses
*ShoppingAdsApi* | [**listShopping**](docs/ShoppingAdsApi.md#listshopping) | **GET** /dimensions/shopping | List shopping results
*SiteCrawlerApi* | [**compareSiteCrawls**](docs/SiteCrawlerApi.md#comparesitecrawls) | **GET** /site_crawls/{id}/compare | Compare two Site Crawler runs
*SiteCrawlerApi* | [**controlSiteCrawl**](docs/SiteCrawlerApi.md#controlsitecrawloperation) | **POST** /site_crawls/{id}/control | Control an active Site Crawler run
*SiteCrawlerApi* | [**createSiteCrawlExport**](docs/SiteCrawlerApi.md#createsitecrawlexportoperation) | **POST** /site_crawls/{id}/exports | Create a Site Crawler bulk export
*SiteCrawlerApi* | [**createSiteCrawlExtraction**](docs/SiteCrawlerApi.md#createsitecrawlextractionoperation) | **POST** /site_crawl_extractions | Create a custom Site Crawler extraction
*SiteCrawlerApi* | [**deleteSiteCrawlExtraction**](docs/SiteCrawlerApi.md#deletesitecrawlextraction) | **DELETE** /site_crawl_extractions/{id} | Delete a custom Site Crawler extraction
*SiteCrawlerApi* | [**getSiteCrawl**](docs/SiteCrawlerApi.md#getsitecrawl) | **GET** /site_crawls/{id} | Get a Site Crawler run summary
*SiteCrawlerApi* | [**getSiteCrawlExport**](docs/SiteCrawlerApi.md#getsitecrawlexport) | **GET** /site_crawls/{id}/exports/{export_id} | Get Site Crawler export status &amp; download URL
*SiteCrawlerApi* | [**getSiteCrawlInlinks**](docs/SiteCrawlerApi.md#getsitecrawlinlinks) | **GET** /site_crawls/{id}/inlinks | List internal body inlinks for a URL
*SiteCrawlerApi* | [**getSiteCrawlIssues**](docs/SiteCrawlerApi.md#getsitecrawlissues) | **GET** /site_crawls/{id}/issues | List Site Crawler issues (5-state diff)
*SiteCrawlerApi* | [**getSiteCrawlLiveTelemetry**](docs/SiteCrawlerApi.md#getsitecrawllivetelemetry) | **GET** /site_crawls/{id}/live | Get live Site Crawler telemetry
*SiteCrawlerApi* | [**getSiteCrawlLogsJoin**](docs/SiteCrawlerApi.md#getsitecrawllogsjoin) | **GET** /site_crawls/{id}/logs_join | Get Crawl x Logs cross-join report
*SiteCrawlerApi* | [**getSiteCrawlPageContent**](docs/SiteCrawlerApi.md#getsitecrawlpagecontent) | **GET** /site_crawls/{id}/page_content | Fetch archived page Markdown or HTML (+ optional diff)
*SiteCrawlerApi* | [**getSiteCrawlSegments**](docs/SiteCrawlerApi.md#getsitecrawlsegments) | **GET** /site_crawls/{id}/segments | Get Site Crawler metrics by URL Segment
*SiteCrawlerApi* | [**getSiteCrawlStructure**](docs/SiteCrawlerApi.md#getsitecrawlstructure) | **GET** /site_crawls/{id}/structure | Get Site Crawler structure report
*SiteCrawlerApi* | [**inspectSiteCrawlUrl**](docs/SiteCrawlerApi.md#inspectsitecrawlurl) | **GET** /site_crawls/{id}/url | Inspect a single crawled URL (360-degree dossier)
*SiteCrawlerApi* | [**listSiteCrawlExtractions**](docs/SiteCrawlerApi.md#listsitecrawlextractions) | **GET** /site_crawl_extractions | List custom Site Crawler extractions
*SiteCrawlerApi* | [**listSiteCrawls**](docs/SiteCrawlerApi.md#listsitecrawls) | **GET** /site_crawls | List Site Crawler runs
*SiteCrawlerApi* | [**querySiteCrawlUrls**](docs/SiteCrawlerApi.md#querysitecrawlurlsoperation) | **POST** /site_crawls/{id}/urls/query | Query crawled URLs
*SiteCrawlerApi* | [**runSiteCrawlExtractions**](docs/SiteCrawlerApi.md#runsitecrawlextractionsoperation) | **POST** /site_crawls/{id}/extractions/run | Re-run custom extractions on 30-day HTML archive
*SiteCrawlerApi* | [**startSiteCrawl**](docs/SiteCrawlerApi.md#startsitecrawloperation) | **POST** /site_crawls | Start a Site Crawler run
*SourcesCitationIntelligenceApi* | [**addUrlListEntries**](docs/SourcesCitationIntelligenceApi.md#addurllistentries) | **POST** /url_lists/{id}/entries | Add entries to a URL list
*SourcesCitationIntelligenceApi* | [**createUrlList**](docs/SourcesCitationIntelligenceApi.md#createurllist) | **POST** /url_lists | Create a URL list
*SourcesCitationIntelligenceApi* | [**deleteUrlList**](docs/SourcesCitationIntelligenceApi.md#deleteurllist) | **DELETE** /url_lists/{id} | Delete a URL list
*SourcesCitationIntelligenceApi* | [**getCitedUrlContent**](docs/SourcesCitationIntelligenceApi.md#getcitedurlcontent) | **GET** /citation_intelligence/urls/{url_sha256}/content | Cited URL cached content
*SourcesCitationIntelligenceApi* | [**getCitedUrlDetail**](docs/SourcesCitationIntelligenceApi.md#getcitedurldetail) | **GET** /citation_intelligence/urls/{url_sha256} | Cited URL detail
*SourcesCitationIntelligenceApi* | [**getMentionsByCitingDomain**](docs/SourcesCitationIntelligenceApi.md#getmentionsbycitingdomain) | **GET** /citation_intelligence/mentions_by_domain | Mention share by citing domain
*SourcesCitationIntelligenceApi* | [**getUrlList**](docs/SourcesCitationIntelligenceApi.md#geturllist) | **GET** /url_lists/{id} | Get a URL list report
*SourcesCitationIntelligenceApi* | [**listCitationGroups**](docs/SourcesCitationIntelligenceApi.md#listcitationgroups) | **GET** /citation_intelligence/groups | Grouped citation intelligence
*SourcesCitationIntelligenceApi* | [**listCitedUrlOccurrences**](docs/SourcesCitationIntelligenceApi.md#listcitedurloccurrences) | **GET** /citation_intelligence/urls/{url_sha256}/occurrences | Cited URL occurrences
*SourcesCitationIntelligenceApi* | [**listSources**](docs/SourcesCitationIntelligenceApi.md#listsources) | **GET** /dimensions/sources | List source URLs
*SourcesCitationIntelligenceApi* | [**listUrlLists**](docs/SourcesCitationIntelligenceApi.md#listurllists) | **GET** /url_lists | List URL lists
*SourcesCitationIntelligenceApi* | [**removeUrlListEntries**](docs/SourcesCitationIntelligenceApi.md#removeurllistentries) | **POST** /url_lists/{id}/entries/remove | Remove entries from a URL list
*SourcesCitationIntelligenceApi* | [**updateUrlList**](docs/SourcesCitationIntelligenceApi.md#updateurllist) | **PATCH** /url_lists/{id} | Update a URL list
*StoreIntegrationsApi* | [**acceptCatalogPromptSuggestions**](docs/StoreIntegrationsApi.md#acceptcatalogpromptsuggestions) | **POST** /catalog_prompt_suggestions/accept | Accept catalog prompt suggestions
*StoreIntegrationsApi* | [**createCatalogPromptSuggestions**](docs/StoreIntegrationsApi.md#createcatalogpromptsuggestions) | **POST** /catalog_prompt_suggestions | Suggest buyer prompts from catalog products
*StoreIntegrationsApi* | [**getStoreConnection**](docs/StoreIntegrationsApi.md#getstoreconnection) | **GET** /store_connection | Match a store to a project
*StoreIntegrationsApi* | [**listAiOrders**](docs/StoreIntegrationsApi.md#listaiorders) | **GET** /ai_orders | Read AI-referred store orders
*StoreIntegrationsApi* | [**listCatalogPromptSuggestions**](docs/StoreIntegrationsApi.md#listcatalogpromptsuggestions) | **GET** /catalog_prompt_suggestions | List catalog prompt suggestions
*StoreIntegrationsApi* | [**rejectCatalogPromptSuggestions**](docs/StoreIntegrationsApi.md#rejectcatalogpromptsuggestions) | **POST** /catalog_prompt_suggestions/reject | Reject catalog prompt suggestions
*StoreIntegrationsApi* | [**replaceAiOrders**](docs/StoreIntegrationsApi.md#replaceaiorders) | **PUT** /ai_orders | Replace AI-referred store orders for a window
*TeamApi* | [**createTeamInvitation**](docs/TeamApi.md#createteaminvitationoperation) | **POST** /team_invitations | Invite a team member
*TeamApi* | [**listTeamInvitations**](docs/TeamApi.md#listteaminvitations) | **GET** /team_invitations | List pending team invitations
*TeamApi* | [**listTeamMembers**](docs/TeamApi.md#listteammembers) | **GET** /team_members | List team members
*TeamApi* | [**removeTeamMember**](docs/TeamApi.md#removeteammember) | **DELETE** /team_members/{id} | Remove a team member
*TeamApi* | [**revokeTeamInvitation**](docs/TeamApi.md#revoketeaminvitation) | **DELETE** /team_invitations/{id} | Revoke a pending team invitation
*TechnicalGEOReportsApi* | [**createTechnicalGeoReports**](docs/TechnicalGEOReportsApi.md#createtechnicalgeoreportsoperation) | **POST** /technical_geo_reports | Run technical GEO analysis
*TechnicalGEOReportsApi* | [**getTechnicalGeoReport**](docs/TechnicalGEOReportsApi.md#gettechnicalgeoreport) | **GET** /technical_geo_reports/{id} | Get a technical GEO report
*TechnicalGEOReportsApi* | [**listTechnicalGeoReports**](docs/TechnicalGEOReportsApi.md#listtechnicalgeoreports) | **GET** /technical_geo_reports | List technical GEO reports
*TechnicalGEOReportsApi* | [**revertTechnicalGeoReportContent**](docs/TechnicalGEOReportsApi.md#reverttechnicalgeoreportcontent) | **POST** /technical_geo_reports/{id}/revert_content | Revert llms.txt report content
*TechnicalGEOReportsApi* | [**updateTechnicalGeoReportContent**](docs/TechnicalGEOReportsApi.md#updatetechnicalgeoreportcontent) | **PATCH** /technical_geo_reports/{id}/content | Edit llms.txt report content
*WebhooksApi* | [**createWebhook**](docs/WebhooksApi.md#createwebhookoperation) | **POST** /webhooks | Create a webhook subscription
*WebhooksApi* | [**deleteWebhook**](docs/WebhooksApi.md#deletewebhook) | **DELETE** /webhooks/{id} | Delete a webhook subscription
*WebhooksApi* | [**listWebhooks**](docs/WebhooksApi.md#listwebhooks) | **GET** /webhooks | List webhook subscriptions
*WebhooksApi* | [**sampleWebhookPayloads**](docs/WebhooksApi.md#samplewebhookpayloads) | **GET** /webhooks/sample/{event_type} | Sample event payloads


### Models

- [AccountAgentUsage](docs/AccountAgentUsage.md)
- [AccountCapacity](docs/AccountCapacity.md)
- [AccountExecutionQuota](docs/AccountExecutionQuota.md)
- [AccountPitchQuota](docs/AccountPitchQuota.md)
- [AccountQuota](docs/AccountQuota.md)
- [Actor](docs/Actor.md)
- [AdRow](docs/AdRow.md)
- [AdsResponse](docs/AdsResponse.md)
- [AdsTotals](docs/AdsTotals.md)
- [AgentBot](docs/AgentBot.md)
- [AgentBotsResponse](docs/AgentBotsResponse.md)
- [AgentReadinessCheck](docs/AgentReadinessCheck.md)
- [AgentReadinessCheckUrlRequest](docs/AgentReadinessCheckUrlRequest.md)
- [AgentReadinessCheckUrlResponse](docs/AgentReadinessCheckUrlResponse.md)
- [AgentReadinessLevelSummary](docs/AgentReadinessLevelSummary.md)
- [AgentReadinessPageCheck](docs/AgentReadinessPageCheck.md)
- [AgentReadinessPageCheckList](docs/AgentReadinessPageCheckList.md)
- [AgentReadinessResponse](docs/AgentReadinessResponse.md)
- [AgentReadinessResponseSummary](docs/AgentReadinessResponseSummary.md)
- [AgentReadinessScanLaunchRequest](docs/AgentReadinessScanLaunchRequest.md)
- [AgentReadinessScanLaunchResponse](docs/AgentReadinessScanLaunchResponse.md)
- [AgentSimulationCreateRequest](docs/AgentSimulationCreateRequest.md)
- [AgentSimulationRun](docs/AgentSimulationRun.md)
- [AgentSimulationRunCreated](docs/AgentSimulationRunCreated.md)
- [AgentSimulationRunDetail](docs/AgentSimulationRunDetail.md)
- [AgentSimulationRunList](docs/AgentSimulationRunList.md)
- [AgentSimulationStep](docs/AgentSimulationStep.md)
- [AgentTrafficDiagnosticsResponse](docs/AgentTrafficDiagnosticsResponse.md)
- [AgentTrafficDiagnosticsResponseCacheStatusesInner](docs/AgentTrafficDiagnosticsResponseCacheStatusesInner.md)
- [AgentTrafficDiagnosticsResponseContentTypesInner](docs/AgentTrafficDiagnosticsResponseContentTypesInner.md)
- [AgentTrafficDiagnosticsResponseHttpMethodsInner](docs/AgentTrafficDiagnosticsResponseHttpMethodsInner.md)
- [AgentTrafficDiagnosticsResponseStatusCodesInner](docs/AgentTrafficDiagnosticsResponseStatusCodesInner.md)
- [AgentTrafficDiagnosticsResponseTopSlowUrlsInner](docs/AgentTrafficDiagnosticsResponseTopSlowUrlsInner.md)
- [AgentTrafficDiagnosticsResponseTtfbDistributionInner](docs/AgentTrafficDiagnosticsResponseTtfbDistributionInner.md)
- [AgentTrafficDiagnosticsResponseVerificationMethodsInner](docs/AgentTrafficDiagnosticsResponseVerificationMethodsInner.md)
- [AgentTrafficDiagnosticsResponseWasteScorecard](docs/AgentTrafficDiagnosticsResponseWasteScorecard.md)
- [AgentTrafficExportCreateRequest](docs/AgentTrafficExportCreateRequest.md)
- [AgentTrafficExportResponse](docs/AgentTrafficExportResponse.md)
- [AgentTrafficReferralOperator](docs/AgentTrafficReferralOperator.md)
- [AgentTrafficReferralsResponse](docs/AgentTrafficReferralsResponse.md)
- [AgentTrafficReferralsResponseTotals](docs/AgentTrafficReferralsResponseTotals.md)
- [AgentTrafficResponse](docs/AgentTrafficResponse.md)
- [AgentTrafficSegmentSummary](docs/AgentTrafficSegmentSummary.md)
- [AgentTrafficSegmentsDimension](docs/AgentTrafficSegmentsDimension.md)
- [AgentTrafficSegmentsResponse](docs/AgentTrafficSegmentsResponse.md)
- [AgentTrafficTotals](docs/AgentTrafficTotals.md)
- [AgentTrafficUrlBotCount](docs/AgentTrafficUrlBotCount.md)
- [AgentTrafficUrlRow](docs/AgentTrafficUrlRow.md)
- [AgentTrafficUrlsFacets](docs/AgentTrafficUrlsFacets.md)
- [AgentTrafficUrlsResponse](docs/AgentTrafficUrlsResponse.md)
- [AiModelCitationRates](docs/AiModelCitationRates.md)
- [AiModelCitationTotals](docs/AiModelCitationTotals.md)
- [AiModelCitationTotalsAllOfDistribution](docs/AiModelCitationTotalsAllOfDistribution.md)
- [AiModelCitationsPerAnswerResponse](docs/AiModelCitationsPerAnswerResponse.md)
- [AiModelCitationsPerAnswerResponseByModelInner](docs/AiModelCitationsPerAnswerResponseByModelInner.md)
- [AiModelCitationsPerAnswerResponseChartInner](docs/AiModelCitationsPerAnswerResponseChartInner.md)
- [AiModelCitationsPerAnswerResponseFilters](docs/AiModelCitationsPerAnswerResponseFilters.md)
- [AiModelCitationsRow](docs/AiModelCitationsRow.md)
- [AiModelDeclineCounts](docs/AiModelDeclineCounts.md)
- [AiModelDeclinedAnswersResponse](docs/AiModelDeclinedAnswersResponse.md)
- [AiModelDeclinedAnswersResponseByPrompt](docs/AiModelDeclinedAnswersResponseByPrompt.md)
- [AiModelDeclinedAnswersResponseByPromptDataInner](docs/AiModelDeclinedAnswersResponseByPromptDataInner.md)
- [AiModelDeclinedAnswersResponseChartInner](docs/AiModelDeclinedAnswersResponseChartInner.md)
- [AiModelDeclinedAnswersResponseFilters](docs/AiModelDeclinedAnswersResponseFilters.md)
- [AiModelDeclinedAnswersResponseSummary](docs/AiModelDeclinedAnswersResponseSummary.md)
- [AiModelInsightsFiltersEcho](docs/AiModelInsightsFiltersEcho.md)
- [AiModelInsightsModel](docs/AiModelInsightsModel.md)
- [AiModelInsightsReportFiltersEcho](docs/AiModelInsightsReportFiltersEcho.md)
- [AiModelInsightsSummaryResponse](docs/AiModelInsightsSummaryResponse.md)
- [AiModelInsightsSummaryResponseSummary](docs/AiModelInsightsSummaryResponseSummary.md)
- [AiModelInsightsSummaryResponseSummaryBrandNetSentimentByModel](docs/AiModelInsightsSummaryResponseSummaryBrandNetSentimentByModel.md)
- [AiModelInsightsSummaryResponseSummaryCitationsByModel](docs/AiModelInsightsSummaryResponseSummaryCitationsByModel.md)
- [AiModelInsightsSummaryResponseSummaryMentionsByModel](docs/AiModelInsightsSummaryResponseSummaryMentionsByModel.md)
- [AiModelInsightsSummaryResponseSummarySentimentMarketShare](docs/AiModelInsightsSummaryResponseSummarySentimentMarketShare.md)
- [AiModelInsightsSummaryResponseSummaryWeightedVisibilityByModel](docs/AiModelInsightsSummaryResponseSummaryWeightedVisibilityByModel.md)
- [AiModelInsightsSummaryResponseSummaryWeightedVisibilityMarketShare](docs/AiModelInsightsSummaryResponseSummaryWeightedVisibilityMarketShare.md)
- [AiModelMentionsRow](docs/AiModelMentionsRow.md)
- [AiModelPositionDistributionBrand](docs/AiModelPositionDistributionBrand.md)
- [AiModelPositionDistributionBrandBucketsInner](docs/AiModelPositionDistributionBrandBucketsInner.md)
- [AiModelPositionDistributionBrandBucketsInnerDataInner](docs/AiModelPositionDistributionBrandBucketsInnerDataInner.md)
- [AiModelPositionDistributionResponse](docs/AiModelPositionDistributionResponse.md)
- [AiModelRateCell](docs/AiModelRateCell.md)
- [AiModelRateMatrix](docs/AiModelRateMatrix.md)
- [AiModelRateMatrixActor](docs/AiModelRateMatrixActor.md)
- [AiModelSentimentCell](docs/AiModelSentimentCell.md)
- [AiModelSentimentMatrixActor](docs/AiModelSentimentMatrixActor.md)
- [AiModelSentimentRow](docs/AiModelSentimentRow.md)
- [AiModelWeightedVisibilityCell](docs/AiModelWeightedVisibilityCell.md)
- [AiModelWeightedVisibilityMatrixActor](docs/AiModelWeightedVisibilityMatrixActor.md)
- [AiModelWeightedVisibilityRow](docs/AiModelWeightedVisibilityRow.md)
- [AiOrdersResponse](docs/AiOrdersResponse.md)
- [AiOrdersResponseBySourceInner](docs/AiOrdersResponseBySourceInner.md)
- [AiOrdersResponseSeriesInner](docs/AiOrdersResponseSeriesInner.md)
- [AiOrdersResponseTotals](docs/AiOrdersResponseTotals.md)
- [AiOrdersUpdateRequest](docs/AiOrdersUpdateRequest.md)
- [AiOrdersUpdateRequestDaysInner](docs/AiOrdersUpdateRequestDaysInner.md)
- [AiOrdersUpdateResponse](docs/AiOrdersUpdateResponse.md)
- [AiOverviewResultCounts](docs/AiOverviewResultCounts.md)
- [AiOverviewResultsResponse](docs/AiOverviewResultsResponse.md)
- [AiOverviewResultsResponseByPrompt](docs/AiOverviewResultsResponseByPrompt.md)
- [AiOverviewResultsResponseByPromptDataInner](docs/AiOverviewResultsResponseByPromptDataInner.md)
- [AiOverviewResultsResponseChartInner](docs/AiOverviewResultsResponseChartInner.md)
- [AiTrafficResponse](docs/AiTrafficResponse.md)
- [AiTrafficResponseBySourceInner](docs/AiTrafficResponseBySourceInner.md)
- [AiTrafficResponseTotals](docs/AiTrafficResponseTotals.md)
- [AllCitationRecord](docs/AllCitationRecord.md)
- [AllCitationsResponse](docs/AllCitationsResponse.md)
- [AllMentionRecord](docs/AllMentionRecord.md)
- [AllMentionsResponse](docs/AllMentionsResponse.md)
- [AnalystScoreRow](docs/AnalystScoreRow.md)
- [AnnotationCreateResponse](docs/AnnotationCreateResponse.md)
- [AnnotationCreateResponseAnnotation](docs/AnnotationCreateResponseAnnotation.md)
- [AnnotationDeleteResponse](docs/AnnotationDeleteResponse.md)
- [AnnotationRecord](docs/AnnotationRecord.md)
- [AnnotationRecordAnnotationCategory](docs/AnnotationRecordAnnotationCategory.md)
- [AnnotationUpdateResponse](docs/AnnotationUpdateResponse.md)
- [AnnotationsResponse](docs/AnnotationsResponse.md)
- [AnswerDetails](docs/AnswerDetails.md)
- [AnswerDetailsLocale](docs/AnswerDetailsLocale.md)
- [AnswerRecord](docs/AnswerRecord.md)
- [AnswersResponse](docs/AnswersResponse.md)
- [ApiError](docs/ApiError.md)
- [ApiErrorError](docs/ApiErrorError.md)
- [ApiKeyInfo](docs/ApiKeyInfo.md)
- [AssignPromptTagsRequest](docs/AssignPromptTagsRequest.md)
- [BingWebmasterListResponse](docs/BingWebmasterListResponse.md)
- [BingWebmasterListResponseDataInner](docs/BingWebmasterListResponseDataInner.md)
- [BingWebmasterMetrics](docs/BingWebmasterMetrics.md)
- [BingWebmasterSummaryResponse](docs/BingWebmasterSummaryResponse.md)
- [BingWebmasterTimeseriesResponse](docs/BingWebmasterTimeseriesResponse.md)
- [BingWebmasterTimeseriesResponseDataInner](docs/BingWebmasterTimeseriesResponseDataInner.md)
- [CatalogProduct](docs/CatalogProduct.md)
- [CatalogPromptSuggestion](docs/CatalogPromptSuggestion.md)
- [CatalogPromptSuggestionIdsRequest](docs/CatalogPromptSuggestionIdsRequest.md)
- [CatalogPromptSuggestionProduct](docs/CatalogPromptSuggestionProduct.md)
- [CatalogPromptSuggestionsAcceptResponse](docs/CatalogPromptSuggestionsAcceptResponse.md)
- [CatalogPromptSuggestionsAcceptResponseAcceptedInner](docs/CatalogPromptSuggestionsAcceptResponseAcceptedInner.md)
- [CatalogPromptSuggestionsAcceptResponseSkippedInner](docs/CatalogPromptSuggestionsAcceptResponseSkippedInner.md)
- [CatalogPromptSuggestionsCreateRequest](docs/CatalogPromptSuggestionsCreateRequest.md)
- [CatalogPromptSuggestionsCreateResponse](docs/CatalogPromptSuggestionsCreateResponse.md)
- [CatalogPromptSuggestionsRejectResponse](docs/CatalogPromptSuggestionsRejectResponse.md)
- [CatalogPromptSuggestionsResponse](docs/CatalogPromptSuggestionsResponse.md)
- [CitationGroupRow](docs/CitationGroupRow.md)
- [CitationGroupRowAggregateDetails](docs/CitationGroupRowAggregateDetails.md)
- [CitationGroupsResponse](docs/CitationGroupsResponse.md)
- [CitationIntelligenceFiltersEcho](docs/CitationIntelligenceFiltersEcho.md)
- [CitationMatchMode](docs/CitationMatchMode.md)
- [CitationPageCache](docs/CitationPageCache.md)
- [CitationPageDetails](docs/CitationPageDetails.md)
- [CitationPageDetailsContent](docs/CitationPageDetailsContent.md)
- [CitationPageMentions](docs/CitationPageMentions.md)
- [CitationPageMentionsBrandsInner](docs/CitationPageMentionsBrandsInner.md)
- [CitationPageMentionsMentionsInner](docs/CitationPageMentionsMentionsInner.md)
- [CitationRecord](docs/CitationRecord.md)
- [CitationSeries](docs/CitationSeries.md)
- [CitationsResponse](docs/CitationsResponse.md)
- [CitedUrlContentResponse](docs/CitedUrlContentResponse.md)
- [CitedUrlDetailsResponse](docs/CitedUrlDetailsResponse.md)
- [CitedUrlDetailsResponseStats](docs/CitedUrlDetailsResponseStats.md)
- [CitedUrlDetailsResponseStatsSourceTypes](docs/CitedUrlDetailsResponseStatsSourceTypes.md)
- [CitedUrlOccurrencesResponse](docs/CitedUrlOccurrencesResponse.md)
- [CitedUrlOccurrencesResponseAllOfData](docs/CitedUrlOccurrencesResponseAllOfData.md)
- [CitingDomainMentionShareResponse](docs/CitingDomainMentionShareResponse.md)
- [CitingDomainMentionShareResponseDataInner](docs/CitingDomainMentionShareResponseDataInner.md)
- [CitingDomainMentionShareResponseDataInnerActorsInner](docs/CitingDomainMentionShareResponseDataInnerActorsInner.md)
- [CmsContentItem](docs/CmsContentItem.md)
- [CmsContentItemResponse](docs/CmsContentItemResponse.md)
- [CmsContentListResponse](docs/CmsContentListResponse.md)
- [CmsContentSummary](docs/CmsContentSummary.md)
- [CmsPublication](docs/CmsPublication.md)
- [CmsSendResponse](docs/CmsSendResponse.md)
- [CmsSite](docs/CmsSite.md)
- [CollectionCreateResponse](docs/CollectionCreateResponse.md)
- [CollectionCreateResponseCollection](docs/CollectionCreateResponseCollection.md)
- [CollectionDeleteResponse](docs/CollectionDeleteResponse.md)
- [CollectionUpdateResponse](docs/CollectionUpdateResponse.md)
- [CollectionUpdateResponseCollection](docs/CollectionUpdateResponseCollection.md)
- [CollectionsResponse](docs/CollectionsResponse.md)
- [CompareSiteCrawls200Response](docs/CompareSiteCrawls200Response.md)
- [Competitor](docs/Competitor.md)
- [CompetitorCitationRecord](docs/CompetitorCitationRecord.md)
- [CompetitorCitationsResponse](docs/CompetitorCitationsResponse.md)
- [CompetitorContentKpis](docs/CompetitorContentKpis.md)
- [CompetitorContentPage](docs/CompetitorContentPage.md)
- [CompetitorContentResponse](docs/CompetitorContentResponse.md)
- [CompetitorContentSiteStatus](docs/CompetitorContentSiteStatus.md)
- [CompetitorCreateResponse](docs/CompetitorCreateResponse.md)
- [CompetitorCreateResponseCompetitor](docs/CompetitorCreateResponseCompetitor.md)
- [CompetitorDeleteResponse](docs/CompetitorDeleteResponse.md)
- [CompetitorDetails](docs/CompetitorDetails.md)
- [CompetitorDiscoveryState](docs/CompetitorDiscoveryState.md)
- [CompetitorMentionRecord](docs/CompetitorMentionRecord.md)
- [CompetitorMentionsResponse](docs/CompetitorMentionsResponse.md)
- [CompetitorSuggestion](docs/CompetitorSuggestion.md)
- [CompetitorSuggestionsResponse](docs/CompetitorSuggestionsResponse.md)
- [CompetitorUpdateResponse](docs/CompetitorUpdateResponse.md)
- [CompetitorUpdateResponseCompetitor](docs/CompetitorUpdateResponseCompetitor.md)
- [ControlSiteCrawl200Response](docs/ControlSiteCrawl200Response.md)
- [ControlSiteCrawlRequest](docs/ControlSiteCrawlRequest.md)
- [CreateAnnotationRequest](docs/CreateAnnotationRequest.md)
- [CreateApiKey201Response](docs/CreateApiKey201Response.md)
- [CreateApiKeyRequest](docs/CreateApiKeyRequest.md)
- [CreateCollectionRequest](docs/CreateCollectionRequest.md)
- [CreateCompetitorRequest](docs/CreateCompetitorRequest.md)
- [CreateOnDemandBatchRequest](docs/CreateOnDemandBatchRequest.md)
- [CreateOnDemandBatchRequestBrand](docs/CreateOnDemandBatchRequestBrand.md)
- [CreateOnDemandBatchRequestCompetitorsInner](docs/CreateOnDemandBatchRequestCompetitorsInner.md)
- [CreateOnDemandBatchRequestLocation](docs/CreateOnDemandBatchRequestLocation.md)
- [CreateProjectDraftRequest](docs/CreateProjectDraftRequest.md)
- [CreateReputationReportRequest](docs/CreateReputationReportRequest.md)
- [CreateSiteCrawlExport201Response](docs/CreateSiteCrawlExport201Response.md)
- [CreateSiteCrawlExportRequest](docs/CreateSiteCrawlExportRequest.md)
- [CreateSiteCrawlExtraction201Response](docs/CreateSiteCrawlExtraction201Response.md)
- [CreateSiteCrawlExtractionRequest](docs/CreateSiteCrawlExtractionRequest.md)
- [CreateTeamInvitation201Response](docs/CreateTeamInvitation201Response.md)
- [CreateTeamInvitationRequest](docs/CreateTeamInvitationRequest.md)
- [CreateTechnicalGeoReportsRequest](docs/CreateTechnicalGeoReportsRequest.md)
- [CreateWebhook201Response](docs/CreateWebhook201Response.md)
- [CreateWebhookRequest](docs/CreateWebhookRequest.md)
- [CustomReportBlock](docs/CustomReportBlock.md)
- [CustomReportDateRange](docs/CustomReportDateRange.md)
- [CustomReportDetailResponse](docs/CustomReportDetailResponse.md)
- [CustomReportFilters](docs/CustomReportFilters.md)
- [CustomReportSchedule](docs/CustomReportSchedule.md)
- [CustomReportSendResponse](docs/CustomReportSendResponse.md)
- [CustomReportSummary](docs/CustomReportSummary.md)
- [CustomReportWidget](docs/CustomReportWidget.md)
- [CustomReportWidgetRef](docs/CustomReportWidgetRef.md)
- [CustomReportsResponse](docs/CustomReportsResponse.md)
- [DeleteSiteCrawlExtraction200Response](docs/DeleteSiteCrawlExtraction200Response.md)
- [DeleteWebhook200Response](docs/DeleteWebhook200Response.md)
- [FactCheckDiffSummary](docs/FactCheckDiffSummary.md)
- [FactCheckFact](docs/FactCheckFact.md)
- [FactCheckFactsResponse](docs/FactCheckFactsResponse.md)
- [FactCheckFactsResponseFilters](docs/FactCheckFactsResponseFilters.md)
- [FactCheckFindingFields](docs/FactCheckFindingFields.md)
- [FactCheckFindingResponse](docs/FactCheckFindingResponse.md)
- [FactCheckFindingResponseAllOfExamples](docs/FactCheckFindingResponseAllOfExamples.md)
- [FactCheckFindingResponseAllOfFact](docs/FactCheckFindingResponseAllOfFact.md)
- [FactCheckFindingResponseAllOfModels](docs/FactCheckFindingResponseAllOfModels.md)
- [FactCheckFindingResponseAllOfPages](docs/FactCheckFindingResponseAllOfPages.md)
- [FactCheckFindingsResponse](docs/FactCheckFindingsResponse.md)
- [FactCheckFindingsResponseDataInner](docs/FactCheckFindingsResponseDataInner.md)
- [FactCheckFindingsResponseFilters](docs/FactCheckFindingsResponseFilters.md)
- [FactCheckQuota](docs/FactCheckQuota.md)
- [FactCheckRun](docs/FactCheckRun.md)
- [FactCheckRunLaunchRequest](docs/FactCheckRunLaunchRequest.md)
- [FactCheckRunLaunchResponse](docs/FactCheckRunLaunchResponse.md)
- [FactCheckRunsResponse](docs/FactCheckRunsResponse.md)
- [FactCheckRunsResponseFilters](docs/FactCheckRunsResponseFilters.md)
- [FactCheckSheet](docs/FactCheckSheet.md)
- [FactCheckSheetCollection](docs/FactCheckSheetCollection.md)
- [FactCheckSheetRef](docs/FactCheckSheetRef.md)
- [FactCheckSheetsResponse](docs/FactCheckSheetsResponse.md)
- [FactCheckSummaryResponse](docs/FactCheckSummaryResponse.md)
- [FactCheckSummaryResponseFindings](docs/FactCheckSummaryResponseFindings.md)
- [FinalizeProjectDraftRequest](docs/FinalizeProjectDraftRequest.md)
- [GeoAlert](docs/GeoAlert.md)
- [GeoAlertEventsInner](docs/GeoAlertEventsInner.md)
- [GeoAlertList](docs/GeoAlertList.md)
- [GeoAudit](docs/GeoAudit.md)
- [GeoAuditArchived](docs/GeoAuditArchived.md)
- [GeoAuditComparison](docs/GeoAuditComparison.md)
- [GeoAuditComparisonChangesInner](docs/GeoAuditComparisonChangesInner.md)
- [GeoAuditCreateRequest](docs/GeoAuditCreateRequest.md)
- [GeoAuditCreateResponse](docs/GeoAuditCreateResponse.md)
- [GeoAuditFinding](docs/GeoAuditFinding.md)
- [GeoAuditFindingList](docs/GeoAuditFindingList.md)
- [GeoAuditIssue](docs/GeoAuditIssue.md)
- [GeoAuditIssueList](docs/GeoAuditIssueList.md)
- [GeoAuditIssueResponse](docs/GeoAuditIssueResponse.md)
- [GeoAuditIssueUpdateRequest](docs/GeoAuditIssueUpdateRequest.md)
- [GeoAuditList](docs/GeoAuditList.md)
- [GeoAuditResponse](docs/GeoAuditResponse.md)
- [GeoAuditRun](docs/GeoAuditRun.md)
- [GeoAuditRunDetail](docs/GeoAuditRunDetail.md)
- [GeoAuditRunList](docs/GeoAuditRunList.md)
- [GeoAuditRunResponse](docs/GeoAuditRunResponse.md)
- [GeoAuditSchedule](docs/GeoAuditSchedule.md)
- [GeoAuditUpdateRequest](docs/GeoAuditUpdateRequest.md)
- [GetAccount200Response](docs/GetAccount200Response.md)
- [GetAccount200ResponseLimits](docs/GetAccount200ResponseLimits.md)
- [GetAccount200ResponseRateLimits](docs/GetAccount200ResponseRateLimits.md)
- [GetAccount200ResponseSubscription](docs/GetAccount200ResponseSubscription.md)
- [GetOnDemandBatch200Response](docs/GetOnDemandBatch200Response.md)
- [GetOnDemandBatchResults200Response](docs/GetOnDemandBatchResults200Response.md)
- [GetOnDemandCredits200Response](docs/GetOnDemandCredits200Response.md)
- [GetOnDemandCredits200ResponseModelsInner](docs/GetOnDemandCredits200ResponseModelsInner.md)
- [GetSiteCrawl200Response](docs/GetSiteCrawl200Response.md)
- [GetSiteCrawlInlinks200Response](docs/GetSiteCrawlInlinks200Response.md)
- [GetSiteCrawlIssues200Response](docs/GetSiteCrawlIssues200Response.md)
- [GetSiteCrawlLiveTelemetry200Response](docs/GetSiteCrawlLiveTelemetry200Response.md)
- [GetSiteCrawlLogsJoin200Response](docs/GetSiteCrawlLogsJoin200Response.md)
- [GetSiteCrawlPageContent200Response](docs/GetSiteCrawlPageContent200Response.md)
- [GetSiteCrawlSegments200Response](docs/GetSiteCrawlSegments200Response.md)
- [GetSiteCrawlStructure200Response](docs/GetSiteCrawlStructure200Response.md)
- [InspectSiteCrawlUrl200Response](docs/InspectSiteCrawlUrl200Response.md)
- [IntelligenceDocumentBlock](docs/IntelligenceDocumentBlock.md)
- [IntelligenceDocumentResponse](docs/IntelligenceDocumentResponse.md)
- [IntelligenceDocumentSource](docs/IntelligenceDocumentSource.md)
- [IntelligenceDocumentUpdateRequest](docs/IntelligenceDocumentUpdateRequest.md)
- [IntelligenceDocumentUpdateRequestChangesInner](docs/IntelligenceDocumentUpdateRequestChangesInner.md)
- [IntelligenceDocumentUpdateResponse](docs/IntelligenceDocumentUpdateResponse.md)
- [IntelligenceDocumentVersion](docs/IntelligenceDocumentVersion.md)
- [IntelligencePageCitations](docs/IntelligencePageCitations.md)
- [IntelligencePageCitationsBefore](docs/IntelligencePageCitationsBefore.md)
- [IntelligencePageCitationsByModelInner](docs/IntelligencePageCitationsByModelInner.md)
- [IntelligencePageCitationsOverTimeInner](docs/IntelligencePageCitationsOverTimeInner.md)
- [IntelligenceTask](docs/IntelligenceTask.md)
- [IntelligenceTaskCreateRequest](docs/IntelligenceTaskCreateRequest.md)
- [IntelligenceTaskDeleteResponse](docs/IntelligenceTaskDeleteResponse.md)
- [IntelligenceTaskDocument](docs/IntelligenceTaskDocument.md)
- [IntelligenceTaskProduct](docs/IntelligenceTaskProduct.md)
- [IntelligenceTaskProductImagesInner](docs/IntelligenceTaskProductImagesInner.md)
- [IntelligenceTaskReadResponse](docs/IntelligenceTaskReadResponse.md)
- [IntelligenceTaskRegenerateRequest](docs/IntelligenceTaskRegenerateRequest.md)
- [IntelligenceTaskSummary](docs/IntelligenceTaskSummary.md)
- [IntelligenceTaskUpdateRequest](docs/IntelligenceTaskUpdateRequest.md)
- [IntelligenceTaskUpdateResponse](docs/IntelligenceTaskUpdateResponse.md)
- [IntelligenceTasksResponse](docs/IntelligenceTasksResponse.md)
- [LaunchRecommendationsRequest](docs/LaunchRecommendationsRequest.md)
- [ListApiKeys200Response](docs/ListApiKeys200Response.md)
- [ListCompetitors200Response](docs/ListCompetitors200Response.md)
- [ListOnDemandBatches200Response](docs/ListOnDemandBatches200Response.md)
- [ListProjects200Response](docs/ListProjects200Response.md)
- [ListSiteCrawlExtractions200Response](docs/ListSiteCrawlExtractions200Response.md)
- [ListSiteCrawls200Response](docs/ListSiteCrawls200Response.md)
- [ListTeamInvitations200Response](docs/ListTeamInvitations200Response.md)
- [ListTeamMembers200Response](docs/ListTeamMembers200Response.md)
- [ListWebhooks200Response](docs/ListWebhooks200Response.md)
- [ListWebhooks200ResponseDataInner](docs/ListWebhooks200ResponseDataInner.md)
- [LlmsTxtTechnicalGeoReport](docs/LlmsTxtTechnicalGeoReport.md)
- [LlmsTxtTechnicalGeoReportResultData](docs/LlmsTxtTechnicalGeoReportResultData.md)
- [LocalBusiness](docs/LocalBusiness.md)
- [LocalBusinessesResponse](docs/LocalBusinessesResponse.md)
- [LocalBusinessesTotals](docs/LocalBusinessesTotals.md)
- [LocalesResponse](docs/LocalesResponse.md)
- [LocationCreateRequest](docs/LocationCreateRequest.md)
- [LocationDeleteResponse](docs/LocationDeleteResponse.md)
- [LocationLookupResponse](docs/LocationLookupResponse.md)
- [LocationMetricsByModel](docs/LocationMetricsByModel.md)
- [LocationMetricsItem](docs/LocationMetricsItem.md)
- [LocationMetricsKpiHighlight](docs/LocationMetricsKpiHighlight.md)
- [LocationMetricsKpis](docs/LocationMetricsKpis.md)
- [LocationMetricsLeader](docs/LocationMetricsLeader.md)
- [LocationMetricsLocation](docs/LocationMetricsLocation.md)
- [LocationMetricsResponse](docs/LocationMetricsResponse.md)
- [LocationResponse](docs/LocationResponse.md)
- [LocationUpdateRequest](docs/LocationUpdateRequest.md)
- [LocationsListResponse](docs/LocationsListResponse.md)
- [MentionRecord](docs/MentionRecord.md)
- [MentionsResponse](docs/MentionsResponse.md)
- [MetricsFiltersEcho](docs/MetricsFiltersEcho.md)
- [ModelsResponse](docs/ModelsResponse.md)
- [OnDemandBatch](docs/OnDemandBatch.md)
- [OnDemandBatchCreated](docs/OnDemandBatchCreated.md)
- [OnDemandItem](docs/OnDemandItem.md)
- [OwnedMediaAgeBucketShare](docs/OwnedMediaAgeBucketShare.md)
- [OwnedMediaCitedItem](docs/OwnedMediaCitedItem.md)
- [OwnedMediaCitedItemStats](docs/OwnedMediaCitedItemStats.md)
- [OwnedMediaCitingAnswer](docs/OwnedMediaCitingAnswer.md)
- [OwnedMediaCitingPromptsResponse](docs/OwnedMediaCitingPromptsResponse.md)
- [OwnedMediaContentTypeShare](docs/OwnedMediaContentTypeShare.md)
- [OwnedMediaCountryShare](docs/OwnedMediaCountryShare.md)
- [OwnedMediaKpiChanges](docs/OwnedMediaKpiChanges.md)
- [OwnedMediaKpis](docs/OwnedMediaKpis.md)
- [OwnedMediaListResponse](docs/OwnedMediaListResponse.md)
- [OwnedMediaModelShare](docs/OwnedMediaModelShare.md)
- [OwnedMediaPlatformActivityPeriod](docs/OwnedMediaPlatformActivityPeriod.md)
- [OwnedMediaPlatformProfiles](docs/OwnedMediaPlatformProfiles.md)
- [OwnedMediaPlatformRollup](docs/OwnedMediaPlatformRollup.md)
- [OwnedMediaPlatformRollupWeeklyInner](docs/OwnedMediaPlatformRollupWeeklyInner.md)
- [OwnedMediaProfile](docs/OwnedMediaProfile.md)
- [OwnedMediaProfileSettings](docs/OwnedMediaProfileSettings.md)
- [OwnedMediaProfilesResponse](docs/OwnedMediaProfilesResponse.md)
- [OwnedMediaProfilesUpdateResponse](docs/OwnedMediaProfilesUpdateResponse.md)
- [OwnedMediaRow](docs/OwnedMediaRow.md)
- [OwnedMediaStoreTotals](docs/OwnedMediaStoreTotals.md)
- [OwnedMediaSummaryActivityPeriod](docs/OwnedMediaSummaryActivityPeriod.md)
- [OwnedMediaSummaryResponse](docs/OwnedMediaSummaryResponse.md)
- [OwnedMediaSummaryResponsePrevious](docs/OwnedMediaSummaryResponsePrevious.md)
- [OwnedMediaWeek](docs/OwnedMediaWeek.md)
- [PaginatedEnvelope](docs/PaginatedEnvelope.md)
- [Ping200Response](docs/Ping200Response.md)
- [Project](docs/Project.md)
- [ProjectCreateRequest](docs/ProjectCreateRequest.md)
- [ProjectCreateRequestCollectionsInner](docs/ProjectCreateRequestCollectionsInner.md)
- [ProjectCreateRequestCompetitorsInner](docs/ProjectCreateRequestCompetitorsInner.md)
- [ProjectCreateRequestOwnedMedia](docs/ProjectCreateRequestOwnedMedia.md)
- [ProjectCreateResponse](docs/ProjectCreateResponse.md)
- [ProjectCreateResponseCollectionsInner](docs/ProjectCreateResponseCollectionsInner.md)
- [ProjectCreateResponseCompetitors](docs/ProjectCreateResponseCompetitors.md)
- [ProjectCreateResponseEmailSubscription](docs/ProjectCreateResponseEmailSubscription.md)
- [ProjectCreateResponseLimits](docs/ProjectCreateResponseLimits.md)
- [ProjectCreateResponsePrompts](docs/ProjectCreateResponsePrompts.md)
- [ProjectCreateResponseSameDomainProjectsInner](docs/ProjectCreateResponseSameDomainProjectsInner.md)
- [ProjectDeleteResponse](docs/ProjectDeleteResponse.md)
- [ProjectDetails](docs/ProjectDetails.md)
- [ProjectDetailsAllOfAgentTraffic](docs/ProjectDetailsAllOfAgentTraffic.md)
- [ProjectDetailsAllOfAiTraffic](docs/ProjectDetailsAllOfAiTraffic.md)
- [ProjectDetailsAllOfBingWebmaster](docs/ProjectDetailsAllOfBingWebmaster.md)
- [ProjectDetailsAllOfBingWebmasterSites](docs/ProjectDetailsAllOfBingWebmasterSites.md)
- [ProjectDetailsAllOfDataCoverage](docs/ProjectDetailsAllOfDataCoverage.md)
- [ProjectDetailsAllOfPitchRun](docs/ProjectDetailsAllOfPitchRun.md)
- [ProjectDetailsAllOfSearchConsole](docs/ProjectDetailsAllOfSearchConsole.md)
- [ProjectDetailsAllOfStats](docs/ProjectDetailsAllOfStats.md)
- [ProjectDetailsAllOfStatsPromptsByBrandKind](docs/ProjectDetailsAllOfStatsPromptsByBrandKind.md)
- [ProjectDraftRecord](docs/ProjectDraftRecord.md)
- [ProjectDraftRecordCompetitorsInner](docs/ProjectDraftRecordCompetitorsInner.md)
- [ProjectDraftRecordOwnedMedia](docs/ProjectDraftRecordOwnedMedia.md)
- [ProjectDraftResponse](docs/ProjectDraftResponse.md)
- [ProjectDraftResponseLimits](docs/ProjectDraftResponseLimits.md)
- [ProjectDraftSuggestions](docs/ProjectDraftSuggestions.md)
- [ProjectDraftSuggestionsCompetitorsInner](docs/ProjectDraftSuggestionsCompetitorsInner.md)
- [ProjectDraftSuggestionsDetails](docs/ProjectDraftSuggestionsDetails.md)
- [ProjectProfile](docs/ProjectProfile.md)
- [ProjectUpdateResponse](docs/ProjectUpdateResponse.md)
- [PromptCategorization](docs/PromptCategorization.md)
- [PromptCategorizationResponse](docs/PromptCategorizationResponse.md)
- [PromptDeleteResponse](docs/PromptDeleteResponse.md)
- [PromptExecutionRecord](docs/PromptExecutionRecord.md)
- [PromptExecutionsResponse](docs/PromptExecutionsResponse.md)
- [PromptGenerationRequest](docs/PromptGenerationRequest.md)
- [PromptGenerationResponse](docs/PromptGenerationResponse.md)
- [PromptGenerationResponseError](docs/PromptGenerationResponseError.md)
- [PromptGenerationResponseParams](docs/PromptGenerationResponseParams.md)
- [PromptRecord](docs/PromptRecord.md)
- [PromptSummaryResponse](docs/PromptSummaryResponse.md)
- [PromptSummaryRow](docs/PromptSummaryRow.md)
- [PromptTagsAssignResponse](docs/PromptTagsAssignResponse.md)
- [PromptTagsRemoveResponse](docs/PromptTagsRemoveResponse.md)
- [PromptsCreateRequest](docs/PromptsCreateRequest.md)
- [PromptsCreateResponse](docs/PromptsCreateResponse.md)
- [PromptsCreateResponseDataInner](docs/PromptsCreateResponseDataInner.md)
- [PromptsImportRequest](docs/PromptsImportRequest.md)
- [PromptsImportRequestRowsInner](docs/PromptsImportRequestRowsInner.md)
- [PromptsImportResponse](docs/PromptsImportResponse.md)
- [PromptsImportResponseRowErrorsInner](docs/PromptsImportResponseRowErrorsInner.md)
- [PromptsResponse](docs/PromptsResponse.md)
- [QueryFanOutRow](docs/QueryFanOutRow.md)
- [QueryFanOutsResponse](docs/QueryFanOutsResponse.md)
- [QuerySearchConsoleRequest](docs/QuerySearchConsoleRequest.md)
- [QuerySiteCrawlUrls200Response](docs/QuerySiteCrawlUrls200Response.md)
- [QuerySiteCrawlUrlsRequest](docs/QuerySiteCrawlUrlsRequest.md)
- [QueryWebAnalyticsRequest](docs/QueryWebAnalyticsRequest.md)
- [RecommendationDetailResponse](docs/RecommendationDetailResponse.md)
- [RecommendationDetailResponseItemCounts](docs/RecommendationDetailResponseItemCounts.md)
- [RecommendationDetailResponseSummary](docs/RecommendationDetailResponseSummary.md)
- [RecommendationItem](docs/RecommendationItem.md)
- [RecommendationItemUpdateResponse](docs/RecommendationItemUpdateResponse.md)
- [RecommendationLaunchResponse](docs/RecommendationLaunchResponse.md)
- [RecommendationLaunchResponseRecommendation](docs/RecommendationLaunchResponseRecommendation.md)
- [RecommendationSummary](docs/RecommendationSummary.md)
- [RecommendationsResponse](docs/RecommendationsResponse.md)
- [RedditAuthorBrand](docs/RedditAuthorBrand.md)
- [RedditBrandShare](docs/RedditBrandShare.md)
- [RedditPositionShare](docs/RedditPositionShare.md)
- [RedditResponse](docs/RedditResponse.md)
- [RedditRow](docs/RedditRow.md)
- [RedditSubredditActivityPeriod](docs/RedditSubredditActivityPeriod.md)
- [RemovePromptTagsRequest](docs/RemovePromptTagsRequest.md)
- [RemoveTeamMember200Response](docs/RemoveTeamMember200Response.md)
- [ReputationReportCreateResponse](docs/ReputationReportCreateResponse.md)
- [ReputationReportScoresResponse](docs/ReputationReportScoresResponse.md)
- [ReputationReportSummary](docs/ReputationReportSummary.md)
- [ReputationReportsResponse](docs/ReputationReportsResponse.md)
- [RevokeApiKey200Response](docs/RevokeApiKey200Response.md)
- [RevokeTeamInvitation200Response](docs/RevokeTeamInvitation200Response.md)
- [RunSiteCrawlExtractions200Response](docs/RunSiteCrawlExtractions200Response.md)
- [RunSiteCrawlExtractionsRequest](docs/RunSiteCrawlExtractionsRequest.md)
- [SampleWebhookPayloads200Response](docs/SampleWebhookPayloads200Response.md)
- [SampleWebhookPayloads200ResponseDataInner](docs/SampleWebhookPayloads200ResponseDataInner.md)
- [SearchConsoleAiComparisonPageRow](docs/SearchConsoleAiComparisonPageRow.md)
- [SearchConsoleAiComparisonResponse](docs/SearchConsoleAiComparisonResponse.md)
- [SearchConsoleAiComparisonResponsePageCoverage](docs/SearchConsoleAiComparisonResponsePageCoverage.md)
- [SearchConsoleAiComparisonResponsePrevious](docs/SearchConsoleAiComparisonResponsePrevious.md)
- [SearchConsoleAiComparisonResponsePreviousDeltas](docs/SearchConsoleAiComparisonResponsePreviousDeltas.md)
- [SearchConsoleAiComparisonResponseTotals](docs/SearchConsoleAiComparisonResponseTotals.md)
- [SearchConsoleAiComparisonSection](docs/SearchConsoleAiComparisonSection.md)
- [SearchConsoleAiComparisonSlice](docs/SearchConsoleAiComparisonSlice.md)
- [SearchConsoleAiMetrics](docs/SearchConsoleAiMetrics.md)
- [SearchConsoleAiShare](docs/SearchConsoleAiShare.md)
- [SearchConsoleAiVisibilityGapsResponse](docs/SearchConsoleAiVisibilityGapsResponse.md)
- [SearchConsoleAiVisibilityGapsResponseDataInner](docs/SearchConsoleAiVisibilityGapsResponseDataInner.md)
- [SearchConsoleBingComparisonResponse](docs/SearchConsoleBingComparisonResponse.md)
- [SearchConsoleBingComparisonResponseCounts](docs/SearchConsoleBingComparisonResponseCounts.md)
- [SearchConsoleBingComparisonResponseDataInner](docs/SearchConsoleBingComparisonResponseDataInner.md)
- [SearchConsoleBingComparisonResponseLeads](docs/SearchConsoleBingComparisonResponseLeads.md)
- [SearchConsoleBrandSplitResponse](docs/SearchConsoleBrandSplitResponse.md)
- [SearchConsoleBrandSplitResponseUnclassified](docs/SearchConsoleBrandSplitResponseUnclassified.md)
- [SearchConsoleCannibalizationResponse](docs/SearchConsoleCannibalizationResponse.md)
- [SearchConsoleCannibalizationResponseDataInner](docs/SearchConsoleCannibalizationResponseDataInner.md)
- [SearchConsoleCannibalizationResponseDataInnerPagesInner](docs/SearchConsoleCannibalizationResponseDataInnerPagesInner.md)
- [SearchConsoleDecayResponse](docs/SearchConsoleDecayResponse.md)
- [SearchConsoleDecayResponseDataInner](docs/SearchConsoleDecayResponseDataInner.md)
- [SearchConsoleExcludedProperty](docs/SearchConsoleExcludedProperty.md)
- [SearchConsoleFiltersInner](docs/SearchConsoleFiltersInner.md)
- [SearchConsoleListResponse](docs/SearchConsoleListResponse.md)
- [SearchConsoleListResponseDataInner](docs/SearchConsoleListResponseDataInner.md)
- [SearchConsoleMetrics](docs/SearchConsoleMetrics.md)
- [SearchConsoleOpportunitiesResponse](docs/SearchConsoleOpportunitiesResponse.md)
- [SearchConsoleOpportunitiesResponseDataInner](docs/SearchConsoleOpportunitiesResponseDataInner.md)
- [SearchConsolePropertiesResponse](docs/SearchConsolePropertiesResponse.md)
- [SearchConsolePropertiesResponseDataInner](docs/SearchConsolePropertiesResponseDataInner.md)
- [SearchConsoleProperty](docs/SearchConsoleProperty.md)
- [SearchConsolePropertyError](docs/SearchConsolePropertyError.md)
- [SearchConsoleQueryResponse](docs/SearchConsoleQueryResponse.md)
- [SearchConsoleQueryResponseColumnsInner](docs/SearchConsoleQueryResponseColumnsInner.md)
- [SearchConsoleQueryResponseMetadata](docs/SearchConsoleQueryResponseMetadata.md)
- [SearchConsoleQueryResponseProperty](docs/SearchConsoleQueryResponseProperty.md)
- [SearchConsoleQueryResponseRowsInner](docs/SearchConsoleQueryResponseRowsInner.md)
- [SearchConsoleRowsResponse](docs/SearchConsoleRowsResponse.md)
- [SearchConsoleRowsResponseDataInner](docs/SearchConsoleRowsResponseDataInner.md)
- [SearchConsoleSchemaResponse](docs/SearchConsoleSchemaResponse.md)
- [SearchConsoleSchemaResponseExamplesInner](docs/SearchConsoleSchemaResponseExamplesInner.md)
- [SearchConsoleSchemaResponsePropertiesInner](docs/SearchConsoleSchemaResponsePropertiesInner.md)
- [SearchConsoleSummaryResponse](docs/SearchConsoleSummaryResponse.md)
- [SearchConsoleSummaryResponseBreakdownInner](docs/SearchConsoleSummaryResponseBreakdownInner.md)
- [SearchConsoleTimeseriesResponse](docs/SearchConsoleTimeseriesResponse.md)
- [SearchConsoleTimeseriesResponseDataInner](docs/SearchConsoleTimeseriesResponseDataInner.md)
- [SendCustomReportRequest](docs/SendCustomReportRequest.md)
- [SentimentBreakdownBrand](docs/SentimentBreakdownBrand.md)
- [SentimentBreakdownCounts](docs/SentimentBreakdownCounts.md)
- [SentimentBreakdownEnvelope](docs/SentimentBreakdownEnvelope.md)
- [SentimentCategoriesResponse](docs/SentimentCategoriesResponse.md)
- [SentimentCategory](docs/SentimentCategory.md)
- [SentimentRecord](docs/SentimentRecord.md)
- [SentimentTagRow](docs/SentimentTagRow.md)
- [SentimentTagsResponse](docs/SentimentTagsResponse.md)
- [SentimentTopicRow](docs/SentimentTopicRow.md)
- [SentimentTopicsResponse](docs/SentimentTopicsResponse.md)
- [SentimentsResponse](docs/SentimentsResponse.md)
- [ShoppingResponse](docs/ShoppingResponse.md)
- [ShoppingRow](docs/ShoppingRow.md)
- [ShoppingTotals](docs/ShoppingTotals.md)
- [SourceRecord](docs/SourceRecord.md)
- [SourcesResponse](docs/SourcesResponse.md)
- [SovResponse](docs/SovResponse.md)
- [SovResponseBreakdownInner](docs/SovResponseBreakdownInner.md)
- [SovResponseCurrentInner](docs/SovResponseCurrentInner.md)
- [SovResponseOthersInner](docs/SovResponseOthersInner.md)
- [SovResponseOverTimeInner](docs/SovResponseOverTimeInner.md)
- [SovResponsePeriodsInner](docs/SovResponsePeriodsInner.md)
- [SovResponseSample](docs/SovResponseSample.md)
- [StartSiteCrawl200Response](docs/StartSiteCrawl200Response.md)
- [StartSiteCrawl201Response](docs/StartSiteCrawl201Response.md)
- [StartSiteCrawlRequest](docs/StartSiteCrawlRequest.md)
- [StoreConnectionResponse](docs/StoreConnectionResponse.md)
- [StoreConnectionResponseAccount](docs/StoreConnectionResponseAccount.md)
- [StoreConnectionResponseCandidatesInner](docs/StoreConnectionResponseCandidatesInner.md)
- [StoreConnectionResponseProject](docs/StoreConnectionResponseProject.md)
- [StudiesResponse](docs/StudiesResponse.md)
- [StudyReportScoresResponse](docs/StudyReportScoresResponse.md)
- [StudyResponse](docs/StudyResponse.md)
- [StudySummary](docs/StudySummary.md)
- [SuggestedPrompt](docs/SuggestedPrompt.md)
- [SuggestedPromptIdsRequest](docs/SuggestedPromptIdsRequest.md)
- [SuggestedPromptsAcceptRequest](docs/SuggestedPromptsAcceptRequest.md)
- [SuggestedPromptsAcceptResponse](docs/SuggestedPromptsAcceptResponse.md)
- [SuggestedPromptsAcceptResponseAcceptedInner](docs/SuggestedPromptsAcceptResponseAcceptedInner.md)
- [SuggestedPromptsRejectResponse](docs/SuggestedPromptsRejectResponse.md)
- [SuggestedPromptsResponse](docs/SuggestedPromptsResponse.md)
- [SummaryResponse](docs/SummaryResponse.md)
- [SummaryResponseAllOfPositionDistribution](docs/SummaryResponseAllOfPositionDistribution.md)
- [SummaryResponseAllOfSummaryValueInner](docs/SummaryResponseAllOfSummaryValueInner.md)
- [TagRef](docs/TagRef.md)
- [TeamAccountRole](docs/TeamAccountRole.md)
- [TeamInvitation](docs/TeamInvitation.md)
- [TeamMember](docs/TeamMember.md)
- [TechnicalGeoReportContentRevertRequest](docs/TechnicalGeoReportContentRevertRequest.md)
- [TechnicalGeoReportContentUpdateRequest](docs/TechnicalGeoReportContentUpdateRequest.md)
- [TechnicalGeoReportContentUpdateRequestEdits](docs/TechnicalGeoReportContentUpdateRequestEdits.md)
- [TechnicalGeoReportContentUpdateResponse](docs/TechnicalGeoReportContentUpdateResponse.md)
- [TechnicalGeoReportResponse](docs/TechnicalGeoReportResponse.md)
- [TechnicalGeoReportSummary](docs/TechnicalGeoReportSummary.md)
- [TechnicalGeoReportsCreateResponse](docs/TechnicalGeoReportsCreateResponse.md)
- [TechnicalGeoReportsCreateResponseFailedReportsInner](docs/TechnicalGeoReportsCreateResponseFailedReportsInner.md)
- [TechnicalGeoReportsResponse](docs/TechnicalGeoReportsResponse.md)
- [TimeseriesPoint](docs/TimeseriesPoint.md)
- [TimeseriesResponse](docs/TimeseriesResponse.md)
- [TimeseriesSeries](docs/TimeseriesSeries.md)
- [TopSourcesResponse](docs/TopSourcesResponse.md)
- [TopSourcesResponseDataInner](docs/TopSourcesResponseDataInner.md)
- [TrackingLocation](docs/TrackingLocation.md)
- [TrackingLocationCandidate](docs/TrackingLocationCandidate.md)
- [TrackingLocationListItem](docs/TrackingLocationListItem.md)
- [TrustpilotReplies](docs/TrustpilotReplies.md)
- [UpdateAnnotationRequest](docs/UpdateAnnotationRequest.md)
- [UpdateCollectionRequest](docs/UpdateCollectionRequest.md)
- [UpdateCompetitorRequest](docs/UpdateCompetitorRequest.md)
- [UpdateOwnedMediaProfilesRequest](docs/UpdateOwnedMediaProfilesRequest.md)
- [UpdateProjectDraftRequest](docs/UpdateProjectDraftRequest.md)
- [UpdateProjectDraftRequestOwnedMedia](docs/UpdateProjectDraftRequestOwnedMedia.md)
- [UpdateProjectRequest](docs/UpdateProjectRequest.md)
- [UpdatePromptRequest](docs/UpdatePromptRequest.md)
- [UpdateRecommendationItemRequest](docs/UpdateRecommendationItemRequest.md)
- [UrlList](docs/UrlList.md)
- [UrlListCreateRequest](docs/UrlListCreateRequest.md)
- [UrlListCreateResponse](docs/UrlListCreateResponse.md)
- [UrlListDeleteResponse](docs/UrlListDeleteResponse.md)
- [UrlListDetailResponse](docs/UrlListDetailResponse.md)
- [UrlListEntriesAddRequest](docs/UrlListEntriesAddRequest.md)
- [UrlListEntriesAddResponse](docs/UrlListEntriesAddResponse.md)
- [UrlListEntriesRemoveRequest](docs/UrlListEntriesRemoveRequest.md)
- [UrlListEntriesRemoveResponse](docs/UrlListEntriesRemoveResponse.md)
- [UrlListEntry](docs/UrlListEntry.md)
- [UrlListEntryInput](docs/UrlListEntryInput.md)
- [UrlListFilters](docs/UrlListFilters.md)
- [UrlListInvalidEntry](docs/UrlListInvalidEntry.md)
- [UrlListStatusCounts](docs/UrlListStatusCounts.md)
- [UrlListSummary](docs/UrlListSummary.md)
- [UrlListUpdateRequest](docs/UrlListUpdateRequest.md)
- [UrlListUpdateResponse](docs/UrlListUpdateResponse.md)
- [UrlListWithCounts](docs/UrlListWithCounts.md)
- [UrlListWithStats](docs/UrlListWithStats.md)
- [UrlListsResponse](docs/UrlListsResponse.md)
- [UrlSegmentationCondition](docs/UrlSegmentationCondition.md)
- [UrlSegmentationCreateRequest](docs/UrlSegmentationCreateRequest.md)
- [UrlSegmentationDeleteResponse](docs/UrlSegmentationDeleteResponse.md)
- [UrlSegmentationDimension](docs/UrlSegmentationDimension.md)
- [UrlSegmentationLimits](docs/UrlSegmentationLimits.md)
- [UrlSegmentationMutationResponse](docs/UrlSegmentationMutationResponse.md)
- [UrlSegmentationPreviewRequest](docs/UrlSegmentationPreviewRequest.md)
- [UrlSegmentationPreviewResponse](docs/UrlSegmentationPreviewResponse.md)
- [UrlSegmentationPreviewSegment](docs/UrlSegmentationPreviewSegment.md)
- [UrlSegmentationRule](docs/UrlSegmentationRule.md)
- [UrlSegmentationSampleUrl](docs/UrlSegmentationSampleUrl.md)
- [UrlSegmentationSuggestedAddition](docs/UrlSegmentationSuggestedAddition.md)
- [UrlSegmentationUpdateRequest](docs/UrlSegmentationUpdateRequest.md)
- [UrlSegmentationsListResponse](docs/UrlSegmentationsListResponse.md)
- [WebAnalyticsQueryResponse](docs/WebAnalyticsQueryResponse.md)
- [WebAnalyticsQueryResponseColumnsInner](docs/WebAnalyticsQueryResponseColumnsInner.md)
- [WebAnalyticsSchemaResponse](docs/WebAnalyticsSchemaResponse.md)

### Authorization


Authentication schemes defined for the API:
<a id="BearerAuth"></a>
#### BearerAuth


- **Type**: HTTP Bearer Token authentication

## About

This TypeScript SDK client supports the [Fetch API](https://fetch.spec.whatwg.org/)
and is automatically generated by the
[OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.134.0`
- Package version: `1.134.0`
- Generator version: `7.24.0`
- Build package: `org.openapitools.codegen.languages.TypeScriptFetchClientCodegen`

The generated npm module supports the following:

- Environments
  * Node.js
  * Webpack
  * Browserify
- Language levels
  * ES5 - you must have a Promises/A+ library installed
  * ES6
- Module systems
  * CommonJS
  * ES6 module system

For more information, please visit [https://llmpulse.ai](https://llmpulse.ai)

## Development

### Building

To build the TypeScript source code, you need to have Node.js and npm installed.
After cloning the repository, navigate to the project directory and run:

```bash
npm install
npm run build
```

### Publishing

Once you've built the package, you can publish it to npm:

```bash
npm publish
```

## License

[MIT](https://opensource.org/license/mit)

# Changelog

## v0.160.0

- 567 operations, 428 paths, 1194 schemas, 46 webhook events.
- Breaking against v0.159.0.
- Changed operations:
  - `GET /v1/contact-groups/{id}`
  - `PATCH /v1/contact-groups/{id}`
  - `POST /v1/contact-groups`
- Changed schemas:
  - `ContactGroupPage`
  - `WebhookDeliveryPage`


## v0.159.0

- 567 operations, 428 paths, 1194 schemas, 46 webhook events.
- Breaking against v0.158.0.
- Added operations:
  - `GET /v1/templates/projects`
  - `GET /v1/templates/projects/{id}`
  - `GET /v1/templates/projects/{id}/archive`
  - `GET /v1/templates/projects/{id}/history`
  - `GET /v1/templates/{id}/transfer`
  - `POST /v1/templates/projects/{id}/archive`
  - `POST /v1/templates/projects/{id}/restore`
  - `POST /v1/templates/{id}/transfer`
  - `POST /v1/templates/{id}/transfer/preview`
  - `POST /v1/templates/{id}/transfer/resume`
- Changed operations:
  - `DELETE /v1/templates/projects/{id}`
  - `DELETE /v1/templates/{id}`
- Changed schemas:
  - `Template`
  - `TemplateSummary`


## v0.158.0

- 557 operations, 421 paths, 1181 schemas, 46 webhook events.
- Breaking against v0.157.2.
- Added operations:
  - `GET /v1/mailboxes/{id}/drafts/{draftId}/design`
  - `GET /v1/mailboxes/{id}/drafts/{draftId}/scheduled-copies`
  - `PATCH /v1/mailboxes/{id}/drafts/{draftId}/design`
  - `POST /v1/mailboxes/{id}/draft-writing`
  - `POST /v1/mailboxes/{id}/drafts/{draftId}/design/suggestions`
  - `POST /v1/mailboxes/{id}/drafts/{draftId}/design/template`
- Changed schemas:
  - `MailboxEmailDraft`
  - `ScheduledMessage`


## v0.157.2

- 551 operations, 416 paths, 1165 schemas, 46 webhook events.
- Compatible against v0.157.1.
- Added operations:
  - `DELETE /v1/template-sections/{id}`
  - `GET /v1/template-sections`
  - `GET /v1/templates/{id}/publications`
  - `PATCH /v1/template-sections/{id}`
  - `POST /v1/template-sections`
  - `POST /v1/template-sections/{id}/insert`
  - `POST /v1/templates/{id}/duplicate`


## v0.157.1

- 544 operations, 412 paths, 1153 schemas, 46 webhook events.
- Compatible against v0.157.0.


## v0.157.0

- 544 operations, 412 paths, 1153 schemas, 46 webhook events.
- Breaking against v0.156.2.
- Changed operations:
  - `POST /v1/organizations/members/invitations`
- Changed schemas:
  - `WhoamiOrganization`


## v0.156.2

- 544 operations, 412 paths, 1152 schemas, 46 webhook events.
- Compatible against v0.156.1.
- Added operations:
  - `GET /v1/mailboxes/follow-ups`
  - `GET /v1/mailboxes/follow-ups/{followUpId}`
  - `GET /v1/mailboxes/waiting`
  - `PATCH /v1/mailboxes/follow-ups/{followUpId}`
  - `POST /v1/mailboxes/follow-ups`


## v0.156.1

- 539 operations, 409 paths, 1133 schemas, 46 webhook events.
- Compatible against v0.156.0.


## v0.156.0

- 539 operations, 409 paths, 1133 schemas, 46 webhook events.
- Breaking against v0.155.1.
- Added operations:
  - `GET /v1/campaign-drafts`
  - `GET /v1/campaign-drafts/{id}`
  - `GET /v1/newsletters/{id}/issues/version`
  - `GET /v1/newsletters/{id}/issues/versions`
  - `POST /v1/campaign-drafts`
  - `POST /v1/campaign-drafts/{id}/discard`
  - `POST /v1/campaign-drafts/{id}/prepare`
  - `POST /v1/campaigns/{id}/review`
  - `POST /v1/journeys/{id}/simulate`
  - `POST /v1/newsletters/{id}/issues/restore`
  - `POST /v1/newsletters/{id}/issues/versions/render`
  - `PUT /v1/campaign-drafts/{id}`
- Changed operations:
  - `GET /v1/campaigns/{id}`
- Changed schemas:
  - `CampaignListItem`
  - `Journey`
  - `JourneyVersion`


## v0.155.1

- 527 operations, 399 paths, 1053 schemas, 46 webhook events.
- Compatible against v0.155.0.
- Added operations:
  - `GET /v1/mailboxes/identities`
  - `GET /v1/mailboxes/threads/batch`


## v0.155.0

- 525 operations, 397 paths, 1045 schemas, 46 webhook events.
- Breaking against v0.154.0.
- Removed operations:
  - `GET /v1/approval-requests/{id}`
  - `GET /v1/approval-requests/{id}/review`
  - `POST /v1/approval-requests`
  - `POST /v1/approval-requests/connections/{connectionId}/approve-all`
  - `POST /v1/approval-requests/propose`
  - `POST /v1/approval-requests/{id}/approve`
  - `POST /v1/approval-requests/{id}/reject`
- Changed schemas:
  - `ApprovalCall`
  - `ApprovalConnectionResult`
  - `ApprovalOutcome`
  - `ApprovalProposal`
  - `ApprovalRequest`
  - `ApprovalRequestCall`
  - `ApprovalRequestId`
  - `ApprovalReview`
  - `ApprovalReviewAudience`
  - `ApprovalReviewCampaign`
  - `ApprovalReviewEmail`
  - `ApprovalReviewItem`
  - `ApprovalReviewMailboxEmail`
  - `ApprovalReviewMailboxMessage`
  - `ApprovalReviewMailboxText`
  - `ApprovalReviewPlaceholders`
  - `ApprovalReviewProblem`
  - `ApprovalReviewServiceAudience`
  - `ApprovalReviewTemplate`
  - `ApprovalReviewText`
  - `ApprovalReviewTopicAudience`
  - `PolicyConnectionId`


## v0.154.0

- 532 operations, 404 paths, 1067 schemas, 46 webhook events.
- Breaking against v0.153.0.
- Changed operations:
  - `DELETE /v1/accounts/{accountId}`
  - `DELETE /v1/agents/{id}`
  - `DELETE /v1/attachments/{id}`
  - `DELETE /v1/brands/{slug}`
  - `DELETE /v1/contact-groups/{id}`
  - `DELETE /v1/contact-groups/{id}/members`
  - `DELETE /v1/contacts/{id}`
  - `DELETE /v1/contacts/{id}/identities/{identityId}`
  - `DELETE /v1/contacts/{id}/tags`
  - `DELETE /v1/conversations/{id}/categories`
  - `DELETE /v1/conversations/{id}/channels`
  - `DELETE /v1/conversations/{id}/contacts`
  - `DELETE /v1/conversations/{id}/tags`
  - `DELETE /v1/custom-fields/{id}`
  - `DELETE /v1/email/blocks/{id}`
  - `DELETE /v1/email/domains/{id}`
  - `DELETE /v1/email/domains/{id}/custom-tracking`
  - `DELETE /v1/email/domains/{id}/warming/batches/{batchId}`
  - `DELETE /v1/email/forwarding/{id}`
  - `DELETE /v1/email/senders/{id}`
  - `DELETE /v1/email/suppressions/{id}`
  - `DELETE /v1/integrations/{integrationId}`
  - `DELETE /v1/journeys/{id}`
  - `DELETE /v1/mailboxes/filters/{filterId}`
  - `DELETE /v1/mailboxes/splits/{splitId}`
  - `DELETE /v1/mailboxes/{id}`
  - `DELETE /v1/mailboxes/{id}/drafts/{draftId}`
  - `DELETE /v1/mailboxes/{id}/endpoints/{endpointId}`
  - `DELETE /v1/mailboxes/{id}/grants/{grantId}`
  - `DELETE /v1/mailboxes/{id}/imports/{importId}`
  - `DELETE /v1/mailboxes/{id}/imports/{importId}/uploads/{archiveId}`
  - `DELETE /v1/mailboxes/{id}/labels/{labelId}`
  - `DELETE /v1/mailboxes/{id}/scheduled/{outboxId}`
  - `DELETE /v1/mailboxes/{id}/threads/{threadId}`
  - `DELETE /v1/mailboxes/{id}/threads/{threadId}/labels`
  - `DELETE /v1/mailboxes/{id}/threads/{threadId}/notes/{noteId}`
  - `DELETE /v1/media/{id}`
  - `DELETE /v1/messages/{id}`
  - `DELETE /v1/namespaces/{id}`
  - `DELETE /v1/namespaces/{id}/portal-links/{linkId}`
  - `DELETE /v1/namespaces/{id}/resources/{type}/{resourceId}`
  - `DELETE /v1/newsletters/{id}`
  - `DELETE /v1/newsletters/{id}/domains/{hostname}`
  - `DELETE /v1/phone-numbers/{id}`
  - `DELETE /v1/policies/{kind}/{id}`
  - `DELETE /v1/template-projects/{projectId}/share-link`
  - `DELETE /v1/templates/families/{id}`
  - `DELETE /v1/templates/families/{id}/members/{templateId}`
  - `DELETE /v1/templates/projects/{id}`
  - `DELETE /v1/templates/{id}`
  - `DELETE /v1/topics/{id}`
  - `DELETE /v1/topics/{id}/forms/{formId}`
  - `DELETE /v1/webhooks/{id}`
  - `DELETE /v1/whatsapp/numbers/{numberId}`
  - `GET /v1/accounts/{accountId}`
  - `GET /v1/agents`
  - `GET /v1/agents/{id}`
  - `GET /v1/agents/{id}/procedure-runs/{runId}`
  - `GET /v1/agents/{id}/procedures`
  - `GET /v1/agents/{id}/procedures/{procedureId}`
  - `GET /v1/agents/{id}/publish-review`
  - `GET /v1/agents/{id}/readiness`
  - `GET /v1/agents/{id}/versions`
  - `GET /v1/agents/{id}/versions/{version}`
  - `GET /v1/answering/routes/{channel}/{destinationId}`
  - `GET /v1/api-keys`
  - `GET /v1/api-keys/{id}`
  - `GET /v1/api-keys/{id}/activity`
  - `GET /v1/api-keys/{id}/stats`
  - `GET /v1/approval-requests/{id}`
  - `GET /v1/approval-requests/{id}/review`
  - `GET /v1/attachments`
  - `GET /v1/attachments/{id}`
  - `GET /v1/attachments/{id}/download-url`
  - `GET /v1/brands/{slug}`
  - `GET /v1/calls`
  - `GET /v1/calls/history`
  - `GET /v1/calls/history/{id}`
  - `GET /v1/calls/{id}`
  - `GET /v1/calls/{id}/recording`
  - `GET /v1/campaigns`
  - `GET /v1/campaigns/{id}`
  - `GET /v1/campaigns/{id}/runs`
  - `GET /v1/campaigns/{id}/runs/{runId}`
  - `GET /v1/campaigns/{id}/runs/{runId}/recipients`
  - `GET /v1/campaigns/{id}/runs/{runId}/report`
  - `GET /v1/contact-groups`
  - `GET /v1/contact-groups/{id}`
  - `GET /v1/contact-groups/{id}/members`
  - `GET /v1/contacts`
  - `GET /v1/contacts/imports/{id}`
  - `GET /v1/contacts/{id}`
  - `GET /v1/contacts/{id}/activity`
  - `GET /v1/contacts/{id}/engagement`
  - `GET /v1/contacts/{id}/events`
  - `GET /v1/contacts/{id}/groups`
  - `GET /v1/conversations`
  - `GET /v1/conversations/{id}`
  - `GET /v1/conversations/{id}/messages`
  - `GET /v1/email/blocks`
  - `GET /v1/email/blocks/logs`
  - `GET /v1/email/catch-all/config`
  - `GET /v1/email/catch-all/stats`
  - `GET /v1/email/domains`
  - `GET /v1/email/domains/{id}`
  - `GET /v1/email/domains/{id}/custom-tracking`
  - `GET /v1/email/domains/{id}/custom-tracking/domain-connect`
  - `GET /v1/email/domains/{id}/deliverability`
  - `GET /v1/email/domains/{id}/domain-connect`
  - `GET /v1/email/domains/{id}/receiving-status`
  - `GET /v1/email/domains/{id}/verification`
  - `GET /v1/email/domains/{id}/warming`
  - `GET /v1/email/forwarding/logs`
  - `GET /v1/email/senders`
  - `GET /v1/email/senders/{id}`
  - `GET /v1/email/senders/{id}/verification`
  - `GET /v1/email/suppressions`
  - `GET /v1/email/tracking/recipients`
  - `GET /v1/integrations`
  - `GET /v1/integrations/catalog/search`
  - `GET /v1/integrations/{integrationId}`
  - `GET /v1/integrations/{integrationId}/calendars`
  - `GET /v1/integrations/{integrationId}/tools`
  - `GET /v1/integrations/{integrationId}/tools/{tool}`
  - `GET /v1/journeys`
  - `GET /v1/journeys/{id}`
  - `GET /v1/journeys/{id}/runs`
  - `GET /v1/journeys/{id}/runs/{runId}`
  - `GET /v1/journeys/{id}/stats`
  - `GET /v1/journeys/{id}/versions/{version}`
  - `GET /v1/logs`
  - `GET /v1/logs/{id}`
  - `GET /v1/mailboxes`
  - `GET /v1/mailboxes/drafts`
  - `GET /v1/mailboxes/filters/runs/{runId}`
  - `GET /v1/mailboxes/filters/{filterId}/caught`
  - `GET /v1/mailboxes/needs-you`
  - `GET /v1/mailboxes/splits`
  - `GET /v1/mailboxes/splits/counts`
  - `GET /v1/mailboxes/threads`
  - `GET /v1/mailboxes/{id}`
  - `GET /v1/mailboxes/{id}/actions`
  - `GET /v1/mailboxes/{id}/actions/{actionId}`
  - `GET /v1/mailboxes/{id}/actions/{actionId}/review`
  - `GET /v1/mailboxes/{id}/addresses`
  - `GET /v1/mailboxes/{id}/agent-activity`
  - `GET /v1/mailboxes/{id}/automated`
  - `GET /v1/mailboxes/{id}/automated/{automatedSendId}`
  - `GET /v1/mailboxes/{id}/drafts`
  - `GET /v1/mailboxes/{id}/drafts/{draftId}`
  - `GET /v1/mailboxes/{id}/events`
  - `GET /v1/mailboxes/{id}/folders`
  - `GET /v1/mailboxes/{id}/grants`
  - `GET /v1/mailboxes/{id}/imports`
  - `GET /v1/mailboxes/{id}/imports/{importId}`
  - `GET /v1/mailboxes/{id}/invites`
  - `GET /v1/mailboxes/{id}/labels`
  - `GET /v1/mailboxes/{id}/messages/{messageId}`
  - `GET /v1/mailboxes/{id}/messages/{messageId}/attachments/{attachmentId}`
  - `GET /v1/mailboxes/{id}/messages/{messageId}/raw`
  - `GET /v1/mailboxes/{id}/scheduled`
  - `GET /v1/mailboxes/{id}/sending-status`
  - `GET /v1/mailboxes/{id}/spam/held`
  - `GET /v1/mailboxes/{id}/threads`
  - `GET /v1/mailboxes/{id}/threads/{threadId}`
  - `GET /v1/mailboxes/{id}/threads/{threadId}/content`
  - `GET /v1/mailboxes/{id}/threads/{threadId}/filter-applications`
  - `GET /v1/mailboxes/{id}/threads/{threadId}/messages`
  - `GET /v1/mailboxes/{id}/threads/{threadId}/notes`
  - `GET /v1/mailboxes/{id}/threads/{threadId}/reader`
  - `GET /v1/media/{id}`
  - `GET /v1/media/{id}/url`
  - `GET /v1/messages`
  - `GET /v1/messages/scheduled`
  - `GET /v1/messages/scheduled/{id}`
  - `GET /v1/messages/{id}`
  - `GET /v1/messages/{id}/content`
  - `GET /v1/messages/{id}/deliveries`
  - `GET /v1/messages/{id}/email`
  - `GET /v1/messages/{id}/events`
  - `GET /v1/messages/{id}/status`
  - `GET /v1/namespaces`
  - `GET /v1/namespaces/{id}`
  - `GET /v1/namespaces/{id}/portal-links`
  - `GET /v1/namespaces/{id}/usage`
  - `GET /v1/newsletters/{id}`
  - `GET /v1/newsletters/{id}/domains`
  - `GET /v1/newsletters/{id}/domains/{hostname}`
  - `GET /v1/newsletters/{id}/issues`
  - `GET /v1/newsletters/{id}/issues/document`
  - `GET /v1/newsletters/{id}/issues/head`
  - `GET /v1/newsletters/{id}/issues/history`
  - `GET /v1/newsletters/{id}/issues/workspace`
  - `GET /v1/operations`
  - `GET /v1/operations/{id}`
  - `GET /v1/phone-numbers/available`
  - `GET /v1/phone-numbers/{id}`
  - `GET /v1/phone-numbers/{id}/answering`
  - `GET /v1/policies/{kind}/{id}`
  - `GET /v1/template-projects/{projectId}/share-link`
  - `GET /v1/templates`
  - `GET /v1/templates/families`
  - `GET /v1/templates/families/{id}`
  - `GET /v1/templates/{id}`
  - `GET /v1/templates/{id}/input-contracts`
  - `GET /v1/templates/{id}/input-contracts/{inputContractId}`
  - `GET /v1/templates/{id}/publications/{publicationId}`
  - `GET /v1/templates/{id}/registrations`
  - `GET /v1/templates/{id}/registrations/{registrationId}`
  - `GET /v1/templates/{id}/repository`
  - `GET /v1/templates/{id}/workspace/history`
  - `GET /v1/topics`
  - `GET /v1/topics/check`
  - `GET /v1/topics/{id}`
  - `GET /v1/topics/{id}/forms`
  - `GET /v1/topics/{id}/forms/{formId}`
  - `GET /v1/topics/{id}/subscriptions`
  - `GET /v1/webhooks`
  - `GET /v1/webhooks/{id}`
  - `GET /v1/webhooks/{id}/logs`
  - `GET /v1/webhooks/{id}/secret`
  - `GET /v1/webhooks/{id}/stats`
  - `GET /v1/whatsapp/accounts`
  - `GET /v1/whatsapp/accounts/{accountId}`
  - `GET /v1/whatsapp/flows/{id}`
  - `GET /v1/whatsapp/flows/{id}/registrations`
  - `GET /v1/whatsapp/flows/{id}/versions`
  - `GET /v1/whatsapp/media/{deliveryId}/download-url`
  - `GET /v1/whatsapp/numbers`
  - `GET /v1/whatsapp/numbers/{numberId}`
  - `GET /v1/whatsapp/numbers/{numberId}/answering`
  - `GET /v1/whatsapp/service-window/billing`
  - `GET /v1/whatsapp/service-window/status`
  - `GET /v1/whatsapp/setup-links`
  - `GET /v1/whatsapp/setup-links/{linkId}`
  - `GET /v1/whatsapp/signup-sessions/{sessionId}`
  - `PATCH /v1/agents/{id}`
  - `PATCH /v1/api-keys/{id}`
  - `PATCH /v1/brands/{slug}`
  - `PATCH /v1/campaigns/{id}`
  - `PATCH /v1/contact-groups/{id}`
  - `PATCH /v1/contacts/{id}`
  - `PATCH /v1/conversations/{id}`
  - `PATCH /v1/custom-fields/{id}`
  - `PATCH /v1/email/blocks/{id}`
  - `PATCH /v1/email/domains/{id}/config`
  - `PATCH /v1/email/domains/{id}/warming/policy`
  - `PATCH /v1/email/forwarding/{id}`
  - `PATCH /v1/email/senders/{id}`
  - `PATCH /v1/integrations/{integrationId}`
  - `PATCH /v1/journeys/{id}`
  - `PATCH /v1/mailboxes/{id}`
  - `PATCH /v1/mailboxes/{id}/drafts/{draftId}`
  - `PATCH /v1/mailboxes/{id}/endpoints/{endpointId}`
  - `PATCH /v1/mailboxes/{id}/grants/{grantId}`
  - `PATCH /v1/mailboxes/{id}/labels/{labelId}`
  - `PATCH /v1/mailboxes/{id}/scheduled/{outboxId}`
  - `PATCH /v1/mailboxes/{id}/threads/{threadId}`
  - `PATCH /v1/mailboxes/{id}/threads/{threadId}/notes/{noteId}`
  - `PATCH /v1/namespaces/{id}`
  - `PATCH /v1/newsletters/{id}`
  - `PATCH /v1/newsletters/{id}/issues`
  - `PATCH /v1/template-projects/{projectId}/share-link`
  - `PATCH /v1/templates/families/{id}`
  - `PATCH /v1/templates/{id}`
  - `PATCH /v1/templates/{id}/workspace`
  - `PATCH /v1/topics/{id}`
  - `PATCH /v1/topics/{id}/forms/{formId}`
  - `PATCH /v1/webhooks/{id}`
  - `PATCH /v1/whatsapp/numbers/{numberId}`
  - `POST /v1/accounts/{accountId}/check`
  - `POST /v1/agents/{id}/continue-on-auto`
  - `POST /v1/agents/{id}/procedures/{procedureId}/runs`
  - `POST /v1/agents/{id}/publish`
  - `POST /v1/agents/{id}/tests/rerun`
  - `POST /v1/agents/{id}/versions`
  - `POST /v1/answering/routes/{channel}/{destinationId}/single`
  - `POST /v1/api-keys/{id}/revoke`
  - `POST /v1/api-keys/{id}/rotate`
  - `POST /v1/approval-requests`
  - `POST /v1/approval-requests/connections/{connectionId}/approve-all`
  - `POST /v1/approval-requests/propose`
  - `POST /v1/approval-requests/{id}/approve`
  - `POST /v1/approval-requests/{id}/reject`
  - `POST /v1/brands/{slug}/default`
  - `POST /v1/calls/{id}/cancel`
  - `POST /v1/campaigns/{id}/archive`
  - `POST /v1/campaigns/{id}/exclusions`
  - `POST /v1/campaigns/{id}/runs`
  - `POST /v1/campaigns/{id}/runs/{runId}/cancel`
  - `POST /v1/campaigns/{id}/runs/{runId}/pause`
  - `POST /v1/campaigns/{id}/runs/{runId}/resume`
  - `POST /v1/contact-groups/{id}/evaluate`
  - `POST /v1/contact-groups/{id}/members`
  - `POST /v1/contacts/{id}/identities`
  - `POST /v1/contacts/{id}/merge`
  - `POST /v1/contacts/{id}/merge-by-connection`
  - `POST /v1/contacts/{id}/tags`
  - `POST /v1/conversations/{id}/categories`
  - `POST /v1/conversations/{id}/channels`
  - `POST /v1/conversations/{id}/contacts`
  - `POST /v1/conversations/{id}/tags`
  - `POST /v1/email/domains/{id}/custom-tracking`
  - `POST /v1/email/domains/{id}/custom-tracking/domain-connect/apply-url`
  - `POST /v1/email/domains/{id}/custom-tracking/domain-connect/complete`
  - `POST /v1/email/domains/{id}/custom-tracking/recheck`
  - `POST /v1/email/domains/{id}/default`
  - `POST /v1/email/domains/{id}/disable-catch-all`
  - `POST /v1/email/domains/{id}/domain-connect/apply-url`
  - `POST /v1/email/domains/{id}/domain-connect/complete`
  - `POST /v1/email/domains/{id}/enable-catch-all`
  - `POST /v1/email/domains/{id}/enable-receiving`
  - `POST /v1/email/domains/{id}/registrar`
  - `POST /v1/email/domains/{id}/rotate-dkim`
  - `POST /v1/email/domains/{id}/verify`
  - `POST /v1/email/domains/{id}/warming`
  - `POST /v1/email/domains/{id}/warming/complete`
  - `POST /v1/email/domains/{id}/warming/pause`
  - `POST /v1/email/domains/{id}/warming/resume`
  - `POST /v1/email/senders`
  - `POST /v1/email/senders/{id}/default`
  - `POST /v1/journeys/{id}/archive`
  - `POST /v1/journeys/{id}/pause`
  - `POST /v1/journeys/{id}/publish`
  - `POST /v1/journeys/{id}/resume`
  - `POST /v1/mailboxes/filters/bundles/{bundleId}/open`
  - `POST /v1/mailboxes/filters/runs/{runId}/undo`
  - `POST /v1/mailboxes/filters/suggestions/{suggestionId}/accept`
  - `POST /v1/mailboxes/filters/suggestions/{suggestionId}/dismiss`
  - `POST /v1/mailboxes/filters/{filterId}/apply`
  - `POST /v1/mailboxes/filters/{filterId}/corrections`
  - `POST /v1/mailboxes/filters/{filterId}/corrections/{correctionId}/undo`
  - `POST /v1/mailboxes/filters/{filterId}/preview`
  - `POST /v1/mailboxes/filters/{filterId}/turn-on`
  - `POST /v1/mailboxes/splits`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/approve`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/cancel`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/deny`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/retry`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/review`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/review/dismiss`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/review/edit`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/review/withdraw`
  - `POST /v1/mailboxes/{id}/drafts`
  - `POST /v1/mailboxes/{id}/drafts/{draftId}/schedule`
  - `POST /v1/mailboxes/{id}/drafts/{draftId}/send`
  - `POST /v1/mailboxes/{id}/drafts/{draftId}/sender`
  - `POST /v1/mailboxes/{id}/endpoints`
  - `POST /v1/mailboxes/{id}/grants`
  - `POST /v1/mailboxes/{id}/imports/uploads`
  - `POST /v1/mailboxes/{id}/imports/{importId}/start`
  - `POST /v1/mailboxes/{id}/imports/{importId}/uploads/{archiveId}/complete`
  - `POST /v1/mailboxes/{id}/imports/{importId}/uploads/{archiveId}/parts`
  - `POST /v1/mailboxes/{id}/labels`
  - `POST /v1/mailboxes/{id}/messages`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/attachments/{attachmentId}/copy`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/forward`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/reply`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/reply-all`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/rsvp`
  - `POST /v1/mailboxes/{id}/pause`
  - `POST /v1/mailboxes/{id}/resume`
  - `POST /v1/mailboxes/{id}/scheduled/{outboxId}/send`
  - `POST /v1/mailboxes/{id}/spam/empty`
  - `POST /v1/mailboxes/{id}/spam/held/{messageId}/discard`
  - `POST /v1/mailboxes/{id}/threads/{threadId}/labels`
  - `POST /v1/mailboxes/{id}/threads/{threadId}/notes`
  - `POST /v1/mailboxes/{id}/threads/{threadId}/unsubscribe`
  - `POST /v1/mailboxes/{id}/trash/empty`
  - `POST /v1/media/{id}/complete`
  - `POST /v1/messages/scheduled/{id}/cancel`
  - `POST /v1/messages/scheduled/{id}/resume`
  - `POST /v1/namespaces/{id}/portal-links`
  - `POST /v1/namespaces/{id}/resources`
  - `POST /v1/newsletters/{id}/domains`
  - `POST /v1/newsletters/{id}/issues`
  - `POST /v1/newsletters/{id}/issues/check`
  - `POST /v1/newsletters/{id}/issues/remove`
  - `POST /v1/newsletters/{id}/issues/render`
  - `POST /v1/newsletters/{id}/issues/save`
  - `POST /v1/operations/{id}/retry`
  - `POST /v1/organizations/deletion-operations`
  - `POST /v1/organizations/members/{userId}/personal-mailbox`
  - `POST /v1/template-projects/{projectId}/share-link`
  - `POST /v1/template-projects/{projectId}/share-link/update`
  - `POST /v1/templates`
  - `POST /v1/templates/families/from-template/{templateId}`
  - `POST /v1/templates/families/{id}/members/{templateId}`
  - `POST /v1/templates/from-brief`
  - `POST /v1/templates/from-website`
  - `POST /v1/templates/projects/{id}/entries`
  - `POST /v1/templates/{id}/publications`
  - `POST /v1/templates/{id}/publications/{publicationId}/render`
  - `POST /v1/templates/{id}/registrations`
  - `POST /v1/templates/{id}/repository/credentials`
  - `POST /v1/templates/{id}/workspace`
  - `POST /v1/templates/{id}/workspace/check`
  - `POST /v1/templates/{id}/workspace/conflicts`
  - `POST /v1/templates/{id}/workspace/diff`
  - `POST /v1/templates/{id}/workspace/fixtures`
  - `POST /v1/templates/{id}/workspace/resources`
  - `POST /v1/templates/{id}/workspace/resources/{resourceId}/remove`
  - `POST /v1/templates/{id}/workspace/restore`
  - `POST /v1/templates/{id}/workspace/save`
  - `POST /v1/topics/{id}/default`
  - `POST /v1/topics/{id}/forms`
  - `POST /v1/topics/{id}/subscriptions`
  - `POST /v1/webhooks/{id}/deliveries/{deliveryId}/redeliver`
  - `POST /v1/webhooks/{id}/rotate-secret`
  - `POST /v1/webhooks/{id}/test`
  - `POST /v1/whatsapp/flows/{id}/endpoint/rotate-secret`
  - `POST /v1/whatsapp/flows/{id}/registrations`
  - `POST /v1/whatsapp/flows/{id}/versions`
  - `POST /v1/whatsapp/numbers/{numberId}/release`
  - `POST /v1/whatsapp/numbers/{numberId}/set-default`
  - `POST /v1/whatsapp/numbers/{numberId}/sync`
  - `POST /v1/whatsapp/setup-links/{linkId}/revoke`
  - `POST /v1/whatsapp/signup-sessions/{sessionId}/complete`
  - `PUT /v1/agents/{id}/draft`
  - `PUT /v1/answering/hours`
  - `PUT /v1/answering/routes/{channel}/{destinationId}`
  - `PUT /v1/contacts/{id}/identities/{identityId}/consent/{channel}`
  - `PUT /v1/journeys/{id}/draft`
  - `PUT /v1/mailboxes/filters/{filterId}`
  - `PUT /v1/mailboxes/splits/{splitId}`
  - `PUT /v1/phone-numbers/{id}/voice`
  - `PUT /v1/policies/{kind}/{id}`
  - `PUT /v1/templates/{id}/workspace/assets`
  - `PUT /v1/whatsapp/flows/{id}/endpoint`


## v0.153.0

- 532 operations, 404 paths, 1067 schemas, 46 webhook events.
- Breaking against v0.152.2.
- Added operations:
  - `POST /v1/campaigns/estimate-audience`
  - `POST /v1/campaigns/{id}/exclusions`
- Changed operations:
  - `PATCH /v1/campaigns/{id}`
  - `POST /v1/campaigns`
  - `POST /v1/campaigns/preview`
  - `POST /v1/campaigns/test-send`
- Changed schemas:
  - `ApprovalReviewAudience`
  - `CampaignAudience`
  - `CampaignComposition`
  - `CampaignLatestRun`
  - `CampaignRecipientPage`
  - `CampaignRun`
  - `EmailSendMessagePayload`


## v0.152.2

- 530 operations, 402 paths, 1040 schemas, 46 webhook events.
- Compatible against v0.152.1.


## v0.152.1

- 530 operations, 402 paths, 1040 schemas, 46 webhook events.
- Compatible against v0.152.0.
- Added operations:
  - `GET /v1/mailboxes/{id}/actions/{actionId}/review`
  - `GET /v1/mailboxes/{id}/sending-status`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/review`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/review/dismiss`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/review/edit`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/review/withdraw`


## v0.152.0

- 524 operations, 397 paths, 1033 schemas, 46 webhook events.
- Breaking against v0.151.5.
- Removed operations:
  - `POST /v1/agents/{id}/continue-on-standard`
- Added operations:
  - `POST /v1/agents/{id}/continue-on-auto`
- Changed schemas:
  - `AgentModel`
  - `AgentModelCatalog`
  - `AgentModelChoice`
  - `AgentModelFallback`
  - `AgentModelOption`
  - `CreateAgentPayload`
  - `ModelFallbackReason`


## v0.151.5

- 524 operations, 397 paths, 1035 schemas, 46 webhook events.
- Compatible against v0.151.4.


## v0.151.4

- 524 operations, 397 paths, 1035 schemas, 46 webhook events.
- Compatible against v0.151.3.


## v0.151.3

- 524 operations, 397 paths, 1035 schemas, 46 webhook events.
- Compatible against v0.151.2.


## v0.151.2

- 524 operations, 397 paths, 1035 schemas, 46 webhook events.
- Compatible against v0.151.1.


## v0.151.1

- 524 operations, 397 paths, 1035 schemas, 46 webhook events.
- Compatible against v0.151.0.


## v0.151.0

- 524 operations, 397 paths, 1035 schemas, 46 webhook events.
- Breaking against v0.150.2.
- Changed operations:
  - `GET /v1/mailboxes/threads`
  - `GET /v1/mailboxes/{id}/threads`


## v0.150.2

- 524 operations, 397 paths, 1035 schemas, 46 webhook events.
- Compatible against v0.150.1.


## v0.150.1

- 524 operations, 397 paths, 1035 schemas, 46 webhook events.
- Compatible against v0.150.0.


## v0.150.0

- 524 operations, 397 paths, 1035 schemas, 46 webhook events.
- Breaking against v0.149.0.
- Changed operations:
  - `PATCH /v1/organizations/current`


## v0.149.0

- 524 operations, 397 paths, 1033 schemas, 46 webhook events.
- Breaking against v0.148.7.
- Changed schemas:
  - `ApprovalReviewItem`


## v0.148.7

- 524 operations, 397 paths, 1029 schemas, 46 webhook events.
- Compatible against v0.148.6.


## v0.148.6

- 524 operations, 397 paths, 1029 schemas, 46 webhook events.
- Compatible against v0.148.5.
- Added operations:
  - `GET /v1/approval-requests/{id}/review`


## v0.148.5

- 523 operations, 396 paths, 1021 schemas, 46 webhook events.
- Compatible against v0.148.4.


## v0.148.4

- 523 operations, 396 paths, 1020 schemas, 46 webhook events.
- Compatible against v0.148.3.


## v0.148.3

- 523 operations, 396 paths, 1020 schemas, 46 webhook events.
- Compatible against v0.148.2.


## v0.148.2

- 523 operations, 396 paths, 1020 schemas, 46 webhook events.
- Compatible against v0.148.1.


## v0.148.1

- 523 operations, 396 paths, 1020 schemas, 46 webhook events.
- Compatible against v0.148.0.
- Added operations:
  - `GET /v1/answering/hours`
  - `GET /v1/answering/routes`
  - `GET /v1/answering/routes/{channel}/{destinationId}`
  - `GET /v1/calls/history`
  - `GET /v1/calls/history/{id}`
  - `GET /v1/phone-numbers/{id}/answering`
  - `GET /v1/whatsapp/numbers/{numberId}/answering`
  - `POST /v1/answering/preview`
  - `POST /v1/answering/routes/{channel}/{destinationId}/single`
  - `PUT /v1/answering/hours`
  - `PUT /v1/answering/routes/{channel}/{destinationId}`


## v0.148.0

- 512 operations, 387 paths, 982 schemas, 46 webhook events.
- Breaking against v0.147.1.
- Changed schemas:
  - `WhoamiOrganization`


## v0.147.1

- 512 operations, 387 paths, 982 schemas, 46 webhook events.
- Compatible against v0.147.0.


## v0.147.0

- 512 operations, 387 paths, 982 schemas, 46 webhook events.
- Breaking against v0.146.0.
- Changed operations:
  - `GET /v1/agents/{id}/procedure-runs/{runId}`
  - `GET /v1/agents/{id}/procedures`
  - `GET /v1/agents/{id}/procedures/{procedureId}`
  - `POST /v1/agents/{id}/procedures/{procedureId}/runs`
  - `POST /v1/agents/{id}/publish`
  - `POST /v1/agents/{id}/versions`
- Changed schemas:
  - `ReadinessReason`


## v0.146.0

- 512 operations, 387 paths, 982 schemas, 46 webhook events.
- Breaking against v0.145.4.
- Added operations:
  - `GET /v1/agents/{id}/procedure-runs/{runId}`
  - `GET /v1/agents/{id}/procedures`
  - `GET /v1/agents/{id}/procedures/{procedureId}`
  - `GET /v1/agents/{id}/publish-review`
  - `GET /v1/agents/{id}/readiness`
  - `POST /v1/agents/{id}/procedures/{procedureId}/runs`
- Changed operations:
  - `POST /v1/agents/{id}/publish`
  - `POST /v1/agents/{id}/versions`


## v0.145.4

- 506 operations, 381 paths, 942 schemas, 46 webhook events.
- Compatible against v0.145.3.


## v0.145.3

- 506 operations, 381 paths, 941 schemas, 46 webhook events.
- Compatible against v0.145.2.


## v0.145.2

- 506 operations, 381 paths, 938 schemas, 46 webhook events.
- Compatible against v0.145.1.
- Added operations:
  - `POST /v1/mailboxes/{id}/drafts/{draftId}/sender`


## v0.145.1

- 505 operations, 380 paths, 937 schemas, 46 webhook events.
- Compatible against v0.145.0.


## v0.145.0

- 505 operations, 380 paths, 937 schemas, 46 webhook events.
- Breaking against v0.144.0.
- Changed operations:
  - `POST /v1/whatsapp/signup-sessions/{sessionId}/complete`


## v0.144.0

- 505 operations, 380 paths, 937 schemas, 46 webhook events.
- Breaking against v0.143.1.
- Changed operations:
  - `DELETE /v1/phone-numbers/{id}`
  - `GET /v1/phone-numbers`
  - `GET /v1/phone-numbers/available`
  - `GET /v1/phone-numbers/{id}`
  - `PUT /v1/phone-numbers/{id}/voice`


## v0.143.1

- 505 operations, 380 paths, 937 schemas, 46 webhook events.
- Compatible against v0.143.0.


## v0.143.0

- 505 operations, 380 paths, 937 schemas, 46 webhook events.
- Breaking against v0.142.2.
- Changed operations:
  - `GET /v1/calls`
  - `GET /v1/calls/{id}`
  - `GET /v1/calls/{id}/recording`
  - `POST /v1/calls`
  - `POST /v1/calls/{id}/cancel`


## v0.142.2

- 505 operations, 380 paths, 936 schemas, 46 webhook events.
- Compatible against v0.142.1.


## v0.142.1

- 505 operations, 380 paths, 936 schemas, 46 webhook events.
- Compatible against v0.142.0.


## v0.142.0

- 505 operations, 380 paths, 936 schemas, 46 webhook events.
- Breaking against v0.141.1.
- Changed schemas:
  - `ContactGroupMemberPage`
  - `ContactReferenceSummary`
  - `TopicSubscription`


## v0.141.1

- 505 operations, 380 paths, 935 schemas, 46 webhook events.
- Compatible against v0.141.0.


## v0.141.0

- 505 operations, 380 paths, 935 schemas, 46 webhook events.
- Breaking against v0.140.0.
- Changed operations:
  - `GET /v1/analytics/stats`


## v0.140.0

- 505 operations, 380 paths, 935 schemas, 46 webhook events.
- Breaking against v0.139.1.
- Changed operations:
  - `POST /v1/mailboxes/{id}/drafts/{draftId}/send`
  - `POST /v1/mailboxes/{id}/messages`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/forward`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/reply`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/reply-all`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/rsvp`


## v0.139.1

- 505 operations, 380 paths, 934 schemas, 46 webhook events.
- Compatible against v0.139.0.


## v0.139.0

- 505 operations, 380 paths, 934 schemas, 46 webhook events.
- Breaking against v0.138.0.
- Changed schemas:
  - `MailboxEmailDraft`


## v0.138.0

- 505 operations, 380 paths, 933 schemas, 46 webhook events.
- Breaking against v0.137.1.
- Added operations:
  - `GET /v1/mailboxes/{id}/automated`
  - `GET /v1/mailboxes/{id}/automated/{automatedSendId}`
- Changed operations:
  - `GET /v1/email/senders/{id}`
  - `PATCH /v1/email/domains/{id}/config`
- Changed schemas:
  - `EmailSenderPage`
  - `Template`


## v0.137.1

- 503 operations, 378 paths, 920 schemas, 46 webhook events.
- Compatible against v0.137.0.


## v0.137.0

- 503 operations, 378 paths, 920 schemas, 46 webhook events.
- Breaking against v0.136.0.
- Changed operations:
  - `GET /v1/integrations/{integrationId}/calendars`


## v0.136.0

- 503 operations, 378 paths, 920 schemas, 46 webhook events.
- Breaking against v0.135.0.
- Changed schemas:
  - `ContactEvent`
  - `JourneyRunTrigger`


## v0.135.0

- 503 operations, 378 paths, 919 schemas, 46 webhook events.
- Breaking against v0.134.0.
- Added operations:
  - `GET /v1/whatsapp/marketing-limit`
  - `PUT /v1/whatsapp/marketing-limit`
- Changed schemas:
  - `EmailTrackingOverrideV1_1`
  - `EmailTrackingOverrideV1_3`
  - `JourneyDefinition_1`
  - `JourneyNode_1`
  - `JourneySendConfig`
  - `JourneySendConfig_1`
  - `JourneySendNode_1`
  - `OrderedDeliveryPolicy`
  - `ReplaceJourneyDraftPayload`


## v0.134.0

- 501 operations, 377 paths, 919 schemas, 46 webhook events.
- Breaking against v0.133.0.
- Changed schemas:
  - `OrderedMessageAttempt`
  - `OrderedMessageContent`
  - `OrderedMessageDeliveryList`


## v0.133.0

- 501 operations, 377 paths, 917 schemas, 46 webhook events.
- Breaking against v0.132.0.
- Changed schemas:
  - `ReplaceJourneyDraftPayload`


## v0.132.0

- 501 operations, 377 paths, 910 schemas, 46 webhook events.
- Breaking against v0.131.1.
- Removed operations:
  - `POST /v1/whatsapp/signup-sessions/status`
- Added operations:
  - `GET /v1/whatsapp/signup-sessions/{sessionId}`
- Changed operations:
  - `POST /v1/whatsapp/signup-sessions/{sessionId}/complete`


## v0.131.1

- 501 operations, 377 paths, 910 schemas, 46 webhook events.
- Compatible against v0.131.0.


## v0.131.0

- 501 operations, 377 paths, 909 schemas, 46 webhook events.
- Breaking against v0.130.2.
- Changed operations:
  - `GET /v1/messages`
  - `GET /v1/messages/{id}`
  - `GET /v1/messages/{id}/content`
  - `GET /v1/messages/{id}/deliveries`
  - `GET /v1/messages/{id}/status`
  - `POST /v1/messages`
- Changed schemas:
  - `SendMessagePayload`
- Added webhook events:
  - `message.outcome`


## v0.130.2

- 501 operations, 377 paths, 889 schemas, 45 webhook events.
- Compatible against v0.130.1.


## v0.130.1

- 501 operations, 377 paths, 888 schemas, 45 webhook events.
- Compatible against v0.130.0.


## v0.130.0

- 501 operations, 377 paths, 888 schemas, 45 webhook events.
- Breaking against v0.129.1.
- Added operations:
  - `GET /v1/calls`
  - `GET /v1/calls/{id}`
  - `GET /v1/calls/{id}/recording`
  - `POST /v1/calls`
  - `POST /v1/calls/{id}/cancel`
  - `PUT /v1/phone-numbers/{id}/voice`
- Changed operations:
  - `GET /v1/phone-numbers`
  - `GET /v1/phone-numbers/{id}`
  - `POST /v1/phone-numbers`
- Changed schemas:
  - `NamespaceUsage`
- Added webhook events:
  - `call.completed`


## v0.129.1

- 495 operations, 372 paths, 870 schemas, 44 webhook events.
- Compatible against v0.129.0.


## v0.129.0

- 495 operations, 372 paths, 870 schemas, 44 webhook events.
- Breaking against v0.128.0.
- Changed operations:
  - `POST /v1/email/senders/{id}/default`


## v0.128.0

- 495 operations, 372 paths, 869 schemas, 44 webhook events.
- Breaking against v0.127.2.
- Changed schemas:
  - `DraftedMailFilter`
  - `GmailFilterEntry`
  - `MailFilter`
  - `MailFilterCorrection`
  - `MailFilterInput`
  - `SuggestedMailFilter`
  - `UpdateMailFilter`


## v0.127.2

- 495 operations, 372 paths, 866 schemas, 44 webhook events.
- Compatible against v0.127.1.


## v0.127.1

- 495 operations, 372 paths, 866 schemas, 44 webhook events.
- Compatible against v0.127.0.
- Added operations:
  - `GET /v1/integrations/{integrationId}/calendars`


## v0.127.0

- 494 operations, 371 paths, 860 schemas, 44 webhook events.
- Breaking against v0.126.1.
- Changed schemas:
  - `DraftedMailFilter`
  - `GmailFilterEntry`
  - `MailFilter`
  - `MailFilterApplication`
  - `MailFilterInput`
  - `SuggestedMailFilter`
  - `UpdateMailFilter`


## v0.126.1

- 494 operations, 371 paths, 857 schemas, 44 webhook events.
- Compatible against v0.126.0.
- Added operations:
  - `GET /v1/mailboxes/{id}/invites`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/rsvp`


## v0.126.0

- 492 operations, 369 paths, 847 schemas, 44 webhook events.
- Breaking against v0.125.2.
- Changed schemas:
  - `FilterPreview`


## v0.125.2

- 492 operations, 369 paths, 847 schemas, 44 webhook events.
- Compatible against v0.125.1.


## v0.125.1

- 492 operations, 369 paths, 847 schemas, 44 webhook events.
- Compatible against v0.125.0.


## v0.125.0

- 492 operations, 369 paths, 847 schemas, 44 webhook events.
- Breaking against v0.124.1.
- Removed operations:
  - `POST /v1/mailboxes/filters/{filterId}/corrections/withdraw`
- Added operations:
  - `GET /v1/mailboxes/filters/bundles`
  - `POST /v1/mailboxes/filters/bundles/{bundleId}/open`
  - `POST /v1/mailboxes/filters/{filterId}/corrections/{correctionId}/undo`
  - `POST /v1/mailboxes/filters/{filterId}/preview`
- Changed operations:
  - `POST /v1/mailboxes/filters/{filterId}/corrections`
- Changed schemas:
  - `CorrectMailFilterApplication`
  - `CorrectedMailFilter`
  - `DraftedMailFilter`
  - `FilterPreview`
  - `GmailFilterEntry`
  - `MailFilter`
  - `MailFilterApplication`
  - `MailFilterInput`
  - `SuggestedMailFilter`
  - `UpdateMailFilter`
  - `WithdrawMailFilterCorrection`
  - `WithdrawnMailFilterCorrection`


## v0.124.1

- 489 operations, 366 paths, 846 schemas, 44 webhook events.
- Compatible against v0.124.0.
- Added operations:
  - `POST /v1/mailboxes/{id}/threads/{threadId}/unsubscribe`


## v0.124.0

- 488 operations, 365 paths, 843 schemas, 44 webhook events.
- Breaking against v0.123.0.
- Changed operations:
  - `POST /v1/whatsapp/flows/{id}/registrations`


## v0.123.0

- 488 operations, 365 paths, 842 schemas, 44 webhook events.
- Breaking against v0.122.0.
- Added operations:
  - `POST /v1/mailboxes/filters/{filterId}/corrections/withdraw`
- Changed schemas:
  - `CorrectedMailFilter`


## v0.122.0

- 487 operations, 364 paths, 840 schemas, 44 webhook events.
- Breaking against v0.121.0.
- Added operations:
  - `GET /v1/mailboxes/filters/{filterId}/caught`
- Changed schemas:
  - `CorrectedMailFilter`


## v0.121.0

- 486 operations, 363 paths, 839 schemas, 44 webhook events.
- Breaking against v0.120.1.
- Removed operations:
  - `DELETE /v1/whatsapp/business-accounts/{accountId}`
  - `GET /v1/whatsapp/business-accounts`
  - `GET /v1/whatsapp/business-accounts/{accountId}`
  - `PATCH /v1/whatsapp/business-accounts/{accountId}`
  - `POST /v1/whatsapp/business-accounts`
  - `POST /v1/whatsapp/business-accounts/{accountId}/release`
  - `POST /v1/whatsapp/business-accounts/{accountId}/set-default`
  - `POST /v1/whatsapp/business-accounts/{accountId}/sync`
- Added operations:
  - `DELETE /v1/whatsapp/numbers/{numberId}`
  - `GET /v1/whatsapp/accounts`
  - `GET /v1/whatsapp/accounts/{accountId}`
  - `GET /v1/whatsapp/numbers`
  - `GET /v1/whatsapp/numbers/{numberId}`
  - `PATCH /v1/whatsapp/numbers/{numberId}`
  - `POST /v1/whatsapp/numbers/{numberId}/release`
  - `POST /v1/whatsapp/numbers/{numberId}/set-default`
  - `POST /v1/whatsapp/numbers/{numberId}/sync`
  - `POST /v1/whatsapp/signup-sessions`
  - `POST /v1/whatsapp/signup-sessions/status`
  - `POST /v1/whatsapp/signup-sessions/{sessionId}/complete`
- Changed schemas:
  - `CreatedWhatsAppSetupLink`
  - `JourneySendWhatsAppConfig`
  - `MailboxWhatsAppEndpoint`
  - `MailboxWhatsAppEndpointBinding`
  - `RegisterWhatsAppFlowPayload`
  - `RotateWhatsAppFlowEncryptionKeyPayload`
  - `SubmitTemplateRegistrationPayload`
  - `TemplateRegistrationApproval`
  - `WhatsAppBusinessAccountId`
  - `WhatsAppFlowEncryptionKey`
  - `WhatsAppFlowRegistration`
  - `WhatsAppRegistrationTarget`
  - `WhatsAppSetupLink`
  - `WhatsAppTemplateDispatch`
- Added webhook events:
  - `whatsapp.account.connected`
  - `whatsapp.account.updated`
- Changed webhook events:
  - `flow.registration.updated`
  - `message.bounced`
  - `message.complained`
  - `message.delivered`
  - `message.failed`
  - `message.read`
  - `message.received`
  - `message.sent`
  - `template.registration.updated`
  - `whatsapp.number.connected`
  - `whatsapp.number.updated`


## v0.120.1

- 482 operations, 358 paths, 838 schemas, 42 webhook events.
- Compatible against v0.120.0.
- Added operations:
  - `GET /v1/mailboxes/filters/health`
  - `GET /v1/mailboxes/filters/suggestions`
  - `POST /v1/mailboxes/filters/gmail/import`
  - `POST /v1/mailboxes/filters/gmail/preview`
  - `POST /v1/mailboxes/filters/suggestions`
  - `POST /v1/mailboxes/filters/suggestions/{suggestionId}/accept`
  - `POST /v1/mailboxes/filters/suggestions/{suggestionId}/dismiss`
  - `POST /v1/mailboxes/filters/{filterId}/corrections`
  - `POST /v1/mailboxes/filters/{filterId}/turn-on`


## v0.120.0

- 473 operations, 350 paths, 822 schemas, 42 webhook events.
- Breaking against v0.119.0.
- Changed schemas:
  - `MailboxAgentActivity`


## v0.119.0

- 473 operations, 350 paths, 822 schemas, 42 webhook events.
- Breaking against v0.118.0.
- Changed operations:
  - `DELETE /v1/integrations/{integrationId}`
- Changed schemas:
  - `DeleteIntegrationResponse`
  - `Integration`


## v0.118.0

- 473 operations, 350 paths, 821 schemas, 42 webhook events.
- Breaking against v0.117.2.
- Changed schemas:
  - `TopicSubscriptionCheck`


## v0.117.2

- 473 operations, 350 paths, 821 schemas, 42 webhook events.
- Compatible against v0.117.1.
- Added operations:
  - `GET /v1/mailboxes/{id}/threads/{threadId}/filter-applications`


## v0.117.1

- 472 operations, 349 paths, 820 schemas, 42 webhook events.
- Compatible against v0.117.0.
- Added operations:
  - `DELETE /v1/mailboxes/filters/{filterId}`
  - `GET /v1/mailboxes/filters`
  - `GET /v1/mailboxes/filters/runs/{runId}`
  - `POST /v1/mailboxes/filters`
  - `POST /v1/mailboxes/filters/draft`
  - `POST /v1/mailboxes/filters/preview`
  - `POST /v1/mailboxes/filters/runs/{runId}/undo`
  - `POST /v1/mailboxes/filters/{filterId}/apply`
  - `PUT /v1/mailboxes/filters/order`
  - `PUT /v1/mailboxes/filters/{filterId}`


## v0.117.0

- 462 operations, 341 paths, 809 schemas, 42 webhook events.
- Breaking against v0.116.0.
- Removed operations:
  - `GET /v1/integrations/catalog/recipes`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/connections/{provider}`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/handoff`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/whatsapp/{accountId}/challenges/{id}`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/{requestId}`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/readiness`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/setups`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/setups/{id}`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/whatsapp/{accountId}/challenges`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/whatsapp/{accountId}/challenges/{id}/confirm`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/preview`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/setups/{id}/activate`
  - `PUT /v1/integrations/catalog/recipes/post-delivery-check-in/setups/{id}`
- Changed schemas:
  - `ActivateRecipeSetup`
  - `ActivatedRecipeSetup`
  - `Agent`
  - `AgentListItem`
  - `AgentSetupJob`
  - `JourneyDefinition`
  - `RecipeCatalogResponse`
  - `RecipeChallengeStarted`
  - `RecipeChallengeStatus`
  - `RecipeHandoff`
  - `RecipePreviewPayload`
  - `RecipePreviewResponse`
  - `RecipeReadinessResponse`
  - `RecipeSetup`
  - `RecipeSetupReferences`
  - `RecipeSetups`
  - `RecipeTestPayload`
  - `RecipeTestReceipt`
  - `RecipeTestResponse`
  - `ReplaceRecipeSetup`
  - `ShopifyShop`


## v0.116.0

- 476 operations, 354 paths, 826 schemas, 42 webhook events.
- Breaking against v0.115.0.
- Added operations:
  - `POST /v1/approval-requests/connections/{connectionId}/approve-all`
  - `POST /v1/approval-requests/propose`
- Changed operations:
  - `DELETE /v1/policies/{kind}/{id}`
  - `GET /v1/policies/{kind}/{id}`
  - `POST /v1/approval-requests/{id}/approve`
  - `POST /v1/approval-requests/{id}/reject`
  - `PUT /v1/policies/{kind}/{id}`
- Changed schemas:
  - `ApprovalRequest`


## v0.115.0

- 474 operations, 352 paths, 821 schemas, 42 webhook events.
- Breaking against v0.114.9.
- Changed schemas:
  - `MailboxEmailDraft`


## v0.114.9

- 474 operations, 352 paths, 820 schemas, 42 webhook events.
- Compatible against v0.114.8.


## v0.114.8

- 474 operations, 352 paths, 820 schemas, 42 webhook events.
- Compatible against v0.114.7.


## v0.114.7

- 474 operations, 352 paths, 820 schemas, 42 webhook events.
- Compatible against v0.114.6.
- Added operations:
  - `GET /v1/mailboxes/{id}/threads/{threadId}/reader`


## v0.114.6

- 473 operations, 351 paths, 819 schemas, 42 webhook events.
- Compatible against v0.114.5.


## v0.114.5

- 473 operations, 351 paths, 819 schemas, 42 webhook events.
- Compatible against v0.114.4.


## v0.114.4

- 473 operations, 351 paths, 819 schemas, 42 webhook events.
- Compatible against v0.114.3.


## v0.114.3

- 473 operations, 351 paths, 819 schemas, 42 webhook events.
- Compatible against v0.114.2.


## v0.114.2

- 473 operations, 351 paths, 819 schemas, 42 webhook events.
- Compatible against v0.114.1.
- Added webhook events:
  - `whatsapp.number.updated`


## v0.114.1

- 473 operations, 351 paths, 819 schemas, 41 webhook events.
- Compatible against v0.114.0.
- Added operations:
  - `POST /v1/whatsapp/business-accounts/{accountId}/release`


## v0.114.0

- 472 operations, 350 paths, 819 schemas, 41 webhook events.
- Breaking against v0.113.0.
- Changed operations:
  - `GET /v1/accounts/contact-connections`
- Changed schemas:
  - `CampaignRecipientPage`
  - `JourneyRun`
  - `JourneyRunDetail`


## v0.113.0

- 472 operations, 350 paths, 818 schemas, 41 webhook events.
- Breaking against v0.112.0.
- Changed operations:
  - `GET /v1/whatsapp/business-accounts`
  - `GET /v1/whatsapp/business-accounts/{accountId}`
  - `PATCH /v1/whatsapp/business-accounts/{accountId}`
  - `POST /v1/whatsapp/business-accounts`
  - `POST /v1/whatsapp/business-accounts/{accountId}/set-default`
- Changed schemas:
  - `RecipeReadinessResponse`


## v0.112.0

- 472 operations, 350 paths, 818 schemas, 41 webhook events.
- Breaking against v0.111.0.
- Changed schemas:
  - `TopicList`


## v0.111.0

- 472 operations, 350 paths, 818 schemas, 41 webhook events.
- Breaking against v0.110.0.
- Changed operations:
  - `GET /v1/phone-numbers`
  - `GET /v1/phone-numbers/available`
  - `GET /v1/phone-numbers/{id}`
  - `GET /v1/whatsapp/business-accounts`
  - `GET /v1/whatsapp/business-accounts/{accountId}`
  - `PATCH /v1/whatsapp/business-accounts/{accountId}`
  - `POST /v1/phone-numbers`
  - `POST /v1/whatsapp/business-accounts`
  - `POST /v1/whatsapp/business-accounts/{accountId}/set-default`
- Changed schemas:
  - `MailboxSmsEndpoint`
  - `MailboxWhatsAppEndpoint`


## v0.110.0

- 472 operations, 350 paths, 818 schemas, 41 webhook events.
- Breaking against v0.109.6.
- Changed operations:
  - `DELETE /v1/phone-numbers/{id}`
  - `GET /v1/organizations/usage`
  - `POST /v1/phone-numbers`


## v0.109.6

- 472 operations, 350 paths, 818 schemas, 41 webhook events.
- Compatible against v0.109.5.
- Added operations:
  - `DELETE /v1/phone-numbers/{id}`
  - `GET /v1/phone-numbers`
  - `GET /v1/phone-numbers/available`
  - `GET /v1/phone-numbers/{id}`
  - `POST /v1/phone-numbers`


## v0.109.5

- 467 operations, 347 paths, 817 schemas, 41 webhook events.
- Compatible against v0.109.4.
- Added operations:
  - `GET /v1/email/domains/{id}/deliverability`


## v0.109.4

- 466 operations, 346 paths, 815 schemas, 41 webhook events.
- Compatible against v0.109.3.


## v0.109.3

- 466 operations, 346 paths, 815 schemas, 41 webhook events.
- Compatible against v0.109.2.
- Added operations:
  - `PATCH /v1/email/senders/{id}`


## v0.109.2

- 465 operations, 346 paths, 815 schemas, 41 webhook events.
- Compatible against v0.109.1.


## v0.109.1

- 465 operations, 346 paths, 815 schemas, 41 webhook events.
- Compatible against v0.109.0.


## v0.109.0

- 465 operations, 346 paths, 814 schemas, 41 webhook events.
- Breaking against v0.108.2.
- Changed schemas:
  - `JsonObject_1`
  - `WhatsAppTemplateIdContent`
  - `WhatsAppTemplateSlugContent`


## v0.108.2

- 465 operations, 346 paths, 814 schemas, 41 webhook events.
- Compatible against v0.108.1.


## v0.108.1

- 465 operations, 346 paths, 814 schemas, 41 webhook events.
- Compatible against v0.108.0.


## v0.108.0

- 465 operations, 346 paths, 814 schemas, 41 webhook events.
- Breaking against v0.107.1.
- Changed schemas:
  - `Brand`


## v0.107.1

- 465 operations, 346 paths, 814 schemas, 41 webhook events.
- Compatible against v0.107.0.


## v0.107.0

- 465 operations, 346 paths, 813 schemas, 41 webhook events.
- Breaking against v0.106.0.
- Changed schemas:
  - `RecordWhatsAppFlowVersionPayload`


## v0.106.0

- 465 operations, 346 paths, 812 schemas, 41 webhook events.
- Breaking against v0.105.1.
- Changed schemas:
  - `JourneyDefinition`


## v0.105.1

- 465 operations, 346 paths, 812 schemas, 41 webhook events.
- Compatible against v0.105.0.


## v0.105.0

- 465 operations, 346 paths, 812 schemas, 41 webhook events.
- Breaking against v0.104.1.
- Changed operations:
  - `POST /v1/messages`


## v0.104.1

- 465 operations, 346 paths, 812 schemas, 41 webhook events.
- Compatible against v0.104.0.
- Added operations:
  - `GET /v1/logs`
  - `GET /v1/logs/{id}`


## v0.104.0

- 463 operations, 344 paths, 800 schemas, 41 webhook events.
- Breaking against v0.103.1.
- Changed operations:
  - `GET /v1/mailboxes/threads`
  - `GET /v1/mailboxes/{id}/threads`


## v0.103.1

- 463 operations, 344 paths, 800 schemas, 41 webhook events.
- Compatible against v0.103.0.


## v0.103.0

- 463 operations, 344 paths, 800 schemas, 41 webhook events.
- Breaking against v0.102.0.
- Changed operations:
  - `DELETE /v1/whatsapp/business-accounts/{accountId}`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/connections/{provider}`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/whatsapp/{accountId}/challenges/{id}`
  - `GET /v1/newsletters/{id}/issues`
  - `GET /v1/newsletters/{id}/issues/document`
  - `GET /v1/newsletters/{id}/issues/head`
  - `GET /v1/newsletters/{id}/issues/history`
  - `GET /v1/newsletters/{id}/issues/workspace`
  - `GET /v1/templates/{id}/registrations`
  - `GET /v1/templates/{id}/registrations/{registrationId}`
  - `GET /v1/whatsapp/business-accounts`
  - `GET /v1/whatsapp/business-accounts/{accountId}`
  - `GET /v1/whatsapp/flows`
  - `GET /v1/whatsapp/flows/{id}`
  - `GET /v1/whatsapp/flows/{id}/registrations`
  - `GET /v1/whatsapp/flows/{id}/versions`
  - `GET /v1/whatsapp/media/{deliveryId}/download-url`
  - `GET /v1/whatsapp/service-window/billing`
  - `GET /v1/whatsapp/service-window/status`
  - `GET /v1/whatsapp/setup-links`
  - `GET /v1/whatsapp/setup-links/{linkId}`
  - `GET /v1/whatsapp/stats`
  - `GET /v1/whatsapp/templates/stats`
  - `PATCH /v1/newsletters/{id}/issues`
  - `PATCH /v1/whatsapp/business-accounts/{accountId}`
  - `POST /v1/campaigns/preview`
  - `POST /v1/campaigns/test-send`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/whatsapp/{accountId}/challenges`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/whatsapp/{accountId}/challenges/{id}/confirm`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/setups/{id}/activate`
  - `POST /v1/journeys`
  - `POST /v1/journeys/{id}/publish`
  - `POST /v1/journeys/{id}/resume`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/cancel`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/forward`
  - `POST /v1/newsletters/{id}/issues`
  - `POST /v1/newsletters/{id}/issues/check`
  - `POST /v1/newsletters/{id}/issues/remove`
  - `POST /v1/newsletters/{id}/issues/render`
  - `POST /v1/newsletters/{id}/issues/save`
  - `POST /v1/subscriptions`
  - `POST /v1/templates/{id}/registrations`
  - `POST /v1/whatsapp/business-accounts`
  - `POST /v1/whatsapp/business-accounts/{accountId}/set-default`
  - `POST /v1/whatsapp/business-accounts/{accountId}/sync`
  - `POST /v1/whatsapp/flows`
  - `POST /v1/whatsapp/flows/encryption-key/rotate`
  - `POST /v1/whatsapp/flows/{id}/endpoint/rotate-secret`
  - `POST /v1/whatsapp/flows/{id}/registrations`
  - `POST /v1/whatsapp/flows/{id}/versions`
  - `POST /v1/whatsapp/setup-links`
  - `POST /v1/whatsapp/setup-links/{linkId}/revoke`
  - `PUT /v1/journeys/{id}/draft`
  - `PUT /v1/whatsapp/flows/{id}/endpoint`
- Changed schemas:
  - `RecipeReadinessResponse`


## v0.102.0

- 463 operations, 344 paths, 800 schemas, 41 webhook events.
- Breaking against v0.101.0.
- Changed operations:
  - `GET /v1/integrations/catalog/search`
  - `GET /v1/integrations/{integrationId}/tools`
  - `GET /v1/whatsapp/business-accounts`
- Changed schemas:
  - `Integration`
  - `IntegrationCatalogSearchPage`
  - `PaginationMeta`


## v0.101.0

- 463 operations, 344 paths, 801 schemas, 41 webhook events.
- Breaking against v0.100.0.
- Changed operations:
  - `DELETE /v1/newsletters/{id}`
  - `DELETE /v1/newsletters/{id}/domains/{hostname}`
  - `GET /v1/newsletters`
  - `GET /v1/newsletters/{id}`
  - `GET /v1/newsletters/{id}/domains`
  - `GET /v1/newsletters/{id}/domains/{hostname}`
  - `PATCH /v1/newsletters/{id}`
  - `POST /v1/newsletters`
  - `POST /v1/newsletters/{id}/domains`
- Changed schemas:
  - `RecipeReadinessResponse`


## v0.100.0

- 463 operations, 344 paths, 801 schemas, 41 webhook events.
- Breaking against v0.99.0.
- Changed operations:
  - `POST /v1/email/domains/{id}/enable-receiving`
- Changed schemas:
  - `ApiKeyOwner`
  - `Campaign`
  - `CampaignListItem`
  - `CampaignRun`
  - `EmailDomainDetailed`
  - `EmailDomainPage`
  - `FromAddressRequiredError`
  - `ScheduledMessage`


## v0.99.0

- 463 operations, 344 paths, 801 schemas, 41 webhook events.
- Breaking against v0.98.1.
- Changed schemas:
  - `SubmitTemplateRegistrationPayload`
  - `TemplateRegistrationApproval`
  - `WhatsAppBusinessAccountId_1`
  - `WhatsAppBusinessAccountId_2`


## v0.98.1

- 463 operations, 344 paths, 803 schemas, 41 webhook events.
- Compatible against v0.98.0.


## v0.98.0

- 463 operations, 344 paths, 803 schemas, 41 webhook events.
- Breaking against v0.97.0.
- Added operations:
  - `DELETE /v1/mailboxes/{id}/imports/{importId}`
  - `DELETE /v1/mailboxes/{id}/imports/{importId}/uploads/{archiveId}`
  - `POST /v1/mailboxes/{id}/imports/{importId}/uploads/{archiveId}/complete`
  - `POST /v1/mailboxes/{id}/imports/{importId}/uploads/{archiveId}/parts`
- Changed operations:
  - `POST /v1/mailboxes/{id}/imports/uploads`
- Changed schemas:
  - `CreateMailHistoryUpload`


## v0.97.0

- 459 operations, 341 paths, 803 schemas, 41 webhook events.
- Breaking against v0.96.0.
- Added operations:
  - `GET /v1/integrations/catalog/recipes`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/connections/{provider}`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/handoff`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/whatsapp/{accountId}/challenges/{id}`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/{requestId}`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/readiness`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/setups`
  - `GET /v1/integrations/catalog/recipes/post-delivery-check-in/setups/{id}`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/whatsapp/{accountId}/challenges`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/owner-test/whatsapp/{accountId}/challenges/{id}/confirm`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/preview`
  - `POST /v1/integrations/catalog/recipes/post-delivery-check-in/setups/{id}/activate`
  - `PUT /v1/integrations/catalog/recipes/post-delivery-check-in/setups/{id}`
- Changed schemas:
  - `MessageDelivery`
  - `MessageDeliveryList`
  - `SubmitTemplateRegistrationPayload`


## v0.96.0

- 445 operations, 328 paths, 783 schemas, 41 webhook events.
- Breaking against v0.95.1.
- Changed schemas:
  - `MailboxThread`
  - `MailboxThreadSummary`
  - `OrganizationMailboxThreadSummary`


## v0.95.1

- 445 operations, 328 paths, 783 schemas, 41 webhook events.
- Compatible against v0.95.0.


## v0.95.0

- 445 operations, 328 paths, 783 schemas, 41 webhook events.
- Breaking against v0.94.1.
- Removed operations:
  - `GET /v1/mailboxes/{id}/quarantine`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/discard`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/release`
- Added operations:
  - `GET /v1/mailboxes/{id}/spam/held`
  - `POST /v1/mailboxes/{id}/spam/empty`
  - `POST /v1/mailboxes/{id}/spam/held/{messageId}/discard`
- Changed schemas:
  - `ApiKeyMailboxAccess`
  - `CreateWebhookPayload`
  - `MailboxGrant`
  - `MailboxQuarantinePage`
  - `MailboxQuarantinedMessage`
  - `UpdateWebhookPayload`
  - `WebhookEndpoint`
  - `WebhookEndpointListItem`
- Removed webhook events:
  - `mailbox.message.quarantined`
  - `mailbox.message.released`
- Added webhook events:
  - `mailbox.message.spam`


## v0.94.1

- 445 operations, 328 paths, 781 schemas, 42 webhook events.
- Compatible against v0.94.0.
- Added operations:
  - `DELETE /v1/mailboxes/{id}/threads/{threadId}`
  - `POST /v1/mailboxes/{id}/trash/empty`
- Added webhook events:
  - `mailbox.thread.deleted`


## v0.94.0

- 443 operations, 327 paths, 780 schemas, 41 webhook events.
- Breaking against v0.93.1.
- Changed schemas:
  - `IntegrationReturnTo`
  - `ShopifyShop`
  - `TemplateChannelVariantId_1`
  - `TemplateRegistration`


## v0.93.1

- 443 operations, 327 paths, 781 schemas, 41 webhook events.
- Compatible against v0.93.0.


## v0.93.0

- 443 operations, 327 paths, 781 schemas, 41 webhook events.
- Breaking against v0.92.1.
- Changed operations:
  - `POST /v1/templates/families`
- Changed schemas:
  - `TemplateFamily`
  - `TemplateRegistration`
  - `TemplateStarterSuggestion`
- Changed webhook events:
  - `template.registration.updated`


## v0.92.1

- 443 operations, 327 paths, 779 schemas, 41 webhook events.
- Compatible against v0.92.0.


## v0.92.0

- 443 operations, 327 paths, 779 schemas, 41 webhook events.
- Breaking against v0.91.1.
- Removed operations:
  - `DELETE /v1/extension-installations/{id}`
  - `GET /v1/extension-installations`
  - `GET /v1/extension-installations/{id}`
  - `GET /v1/extension-installations/{id}/runs`
  - `GET /v1/extension-installations/{id}/runs/{runId}`
  - `GET /v1/extensions`
  - `GET /v1/extensions/{id}`
  - `GET /v1/extensions/{id}/versions`
  - `GET /v1/extensions/{id}/versions/{versionId}`
  - `POST /v1/extension-installations`
  - `POST /v1/extension-installations/{id}/disable`
  - `POST /v1/extension-installations/{id}/enable`
  - `POST /v1/extension-installations/{id}/upgrade`
  - `POST /v1/extensions`
- Changed schemas:
  - `Extension`
  - `ExtensionBundle`
  - `ExtensionId`
  - `ExtensionInstallation`
  - `ExtensionInstallationPage`
  - `ExtensionInstallationSummary`
  - `ExtensionPage`
  - `ExtensionPermissionDiff`
  - `ExtensionRun`
  - `ExtensionRunList`
  - `ExtensionRunSummary`
  - `ExtensionVersion`
  - `ExtensionVersionChange`
  - `ExtensionVersionId`
  - `ExtensionVersionPage`
  - `ExtensionVersionRef`
  - `ExtensionVersionSummary`
  - `InstallExtensionPayload`
  - `InstallExtensionResponse`
  - `PublishExtensionVersionPayload`
  - `PublishExtensionVersionResponse`
  - `UpgradeExtensionPayload`
  - `UpgradeExtensionResponse`


## v0.91.1

- 457 operations, 338 paths, 802 schemas, 41 webhook events.
- Compatible against v0.91.0.
- Added operations:
  - `POST /v1/contacts/{id}/merge`
  - `POST /v1/contacts/{id}/merge-by-connection`


## v0.91.0

- 455 operations, 336 paths, 800 schemas, 41 webhook events.
- Breaking against v0.90.0.
- Changed schemas:
  - `WhatsAppJourneySendNode`


## v0.90.0

- 455 operations, 336 paths, 798 schemas, 41 webhook events.
- Breaking against v0.89.2.
- Added operations:
  - `POST /v1/agents/{id}/versions`
- Changed schemas:
  - `AgentVersion`
  - `AgentVersionSummary`
  - `PolicyRuleMatch`


## v0.89.2

- 454 operations, 336 paths, 793 schemas, 41 webhook events.
- Compatible against v0.89.1.
- Added operations:
  - `DELETE /v1/accounts/{accountId}`
  - `DELETE /v1/integrations/{integrationId}`
  - `GET /v1/accounts`
  - `GET /v1/accounts/contact-connections`
  - `GET /v1/accounts/{accountId}`
  - `GET /v1/integrations`
  - `GET /v1/integrations/catalog`
  - `GET /v1/integrations/catalog/search`
  - `GET /v1/integrations/{integrationId}`
  - `GET /v1/integrations/{integrationId}/tools`
  - `GET /v1/integrations/{integrationId}/tools/{tool}`
  - `PATCH /v1/integrations/{integrationId}`
  - `POST /v1/accounts/connect`
  - `POST /v1/accounts/{accountId}/check`
  - `POST /v1/integrations`
  - `POST /v1/integrations/catalog/prepare`


## v0.89.1

- 438 operations, 324 paths, 765 schemas, 41 webhook events.
- Compatible against v0.89.0.
- Added operations:
  - `GET /v1/mailboxes/{id}/imports`
  - `GET /v1/mailboxes/{id}/imports/{importId}`
  - `POST /v1/mailboxes/{id}/imports/uploads`
  - `POST /v1/mailboxes/{id}/imports/{importId}/start`


## v0.89.0

- 434 operations, 320 paths, 763 schemas, 41 webhook events.
- Breaking against v0.88.2.
- Removed operations:
  - `DELETE /v1/template-projects/{projectId}/starter`
  - `GET /v1/template-projects/{projectId}/starter`
  - `PATCH /v1/template-projects/{projectId}/starter`
  - `POST /v1/template-projects/{projectId}/starter`
  - `POST /v1/template-projects/{projectId}/starter/update`
- Added operations:
  - `DELETE /v1/template-projects/{projectId}/share-link`
  - `GET /v1/template-projects/{projectId}/share-link`
  - `PATCH /v1/template-projects/{projectId}/share-link`
  - `POST /v1/template-projects/{projectId}/share-link`
  - `POST /v1/template-projects/{projectId}/share-link/update`
- Changed operations:
  - `POST /v1/templates`
- Changed schemas:
  - `CreateTemplatePayload`
  - `TemplateStarterUnavailable`


## v0.88.2

- 434 operations, 320 paths, 763 schemas, 41 webhook events.
- Compatible against v0.88.1.
- Added operations:
  - `DELETE /v1/mailboxes/{id}/scheduled/{outboxId}`
  - `GET /v1/mailboxes/{id}/scheduled`
  - `PATCH /v1/mailboxes/{id}/scheduled/{outboxId}`
  - `POST /v1/mailboxes/{id}/drafts/{draftId}/schedule`
  - `POST /v1/mailboxes/{id}/scheduled/{outboxId}/send`


## v0.88.1

- 429 operations, 316 paths, 753 schemas, 41 webhook events.
- Compatible against v0.88.0.
- Added operations:
  - `DELETE /v1/mailboxes/splits/{splitId}`
  - `GET /v1/mailboxes/splits`
  - `GET /v1/mailboxes/splits/counts`
  - `GET /v1/mailboxes/{id}/addresses`
  - `POST /v1/mailboxes/splits`
  - `PUT /v1/mailboxes/splits/{splitId}`


## v0.88.0

- 423 operations, 312 paths, 753 schemas, 41 webhook events.
- Breaking against v0.87.2.
- Changed schemas:
  - `CreateEventPayload`
  - `JourneyCustomEventName`


## v0.87.2

- 423 operations, 312 paths, 753 schemas, 41 webhook events.
- Compatible against v0.87.1.
- Added operations:
  - `GET /v1/approval-requests/{id}`
  - `POST /v1/approval-requests`
  - `POST /v1/approval-requests/{id}/approve`
  - `POST /v1/approval-requests/{id}/reject`


## v0.87.1

- 419 operations, 308 paths, 750 schemas, 41 webhook events.
- Compatible against v0.87.0.


## v0.87.0

- 419 operations, 308 paths, 750 schemas, 41 webhook events.
- Breaking against v0.86.0.
- Added operations:
  - `DELETE /v1/template-projects/{projectId}/starter`
  - `GET /v1/template-projects/{projectId}/starter`
  - `PATCH /v1/template-projects/{projectId}/starter`
  - `POST /v1/template-projects/{projectId}/starter`
  - `POST /v1/template-projects/{projectId}/starter/update`
- Changed schemas:
  - `CreateTemplatePayload`


## v0.86.0

- 414 operations, 306 paths, 748 schemas, 41 webhook events.
- Breaking against v0.85.1.
- Changed operations:
  - `GET /v1/analytics/hourly-distribution`
  - `GET /v1/analytics/stats`


## v0.85.1

- 414 operations, 306 paths, 748 schemas, 41 webhook events.
- Compatible against v0.85.0.
- Added operations:
  - `DELETE /v1/whatsapp/business-accounts/{accountId}`
  - `GET /v1/templates/{id}/registrations`
  - `GET /v1/templates/{id}/registrations/{registrationId}`
  - `GET /v1/whatsapp/business-accounts`
  - `GET /v1/whatsapp/business-accounts/{accountId}`
  - `GET /v1/whatsapp/flows`
  - `GET /v1/whatsapp/flows/{id}`
  - `GET /v1/whatsapp/flows/{id}/registrations`
  - `GET /v1/whatsapp/flows/{id}/versions`
  - `GET /v1/whatsapp/media/{deliveryId}/download-url`
  - `GET /v1/whatsapp/service-window/billing`
  - `GET /v1/whatsapp/service-window/status`
  - `GET /v1/whatsapp/setup-links`
  - `GET /v1/whatsapp/setup-links/{linkId}`
  - `GET /v1/whatsapp/stats`
  - `GET /v1/whatsapp/templates/stats`
  - `PATCH /v1/whatsapp/business-accounts/{accountId}`
  - `POST /v1/templates/{id}/registrations`
  - `POST /v1/whatsapp/business-accounts`
  - `POST /v1/whatsapp/business-accounts/{accountId}/set-default`
  - `POST /v1/whatsapp/business-accounts/{accountId}/sync`
  - `POST /v1/whatsapp/flows`
  - `POST /v1/whatsapp/flows/encryption-key/rotate`
  - `POST /v1/whatsapp/flows/{id}/endpoint/rotate-secret`
  - `POST /v1/whatsapp/flows/{id}/registrations`
  - `POST /v1/whatsapp/flows/{id}/versions`
  - `POST /v1/whatsapp/setup-links`
  - `POST /v1/whatsapp/setup-links/{linkId}/revoke`
  - `PUT /v1/whatsapp/flows/{id}/endpoint`


## v0.85.0

- 385 operations, 285 paths, 708 schemas, 41 webhook events.
- Breaking against v0.84.0.
- Changed webhook events:
  - `message.received`


## v0.84.0

- 385 operations, 285 paths, 708 schemas, 41 webhook events.
- Breaking against v0.83.0.
- Changed operations:
  - `GET /v1/newsletters/{id}/issues/document`
  - `GET /v1/newsletters/{id}/issues/workspace`
  - `GET /v1/templates/{id}/publications/{publicationId}`
  - `PATCH /v1/email/domains/{id}/config`
  - `PATCH /v1/newsletters/{id}/issues`
  - `PATCH /v1/organizations/current`
  - `PATCH /v1/templates/{id}/workspace`
  - `POST /v1/email/senders`
  - `POST /v1/newsletters/{id}/issues`
  - `POST /v1/newsletters/{id}/issues/check`
  - `POST /v1/newsletters/{id}/issues/remove`
  - `POST /v1/newsletters/{id}/issues/render`
  - `POST /v1/newsletters/{id}/issues/save`
  - `POST /v1/organizations/members/invitations`
  - `POST /v1/templates/{id}/publications`
  - `POST /v1/templates/{id}/workspace`
  - `POST /v1/templates/{id}/workspace/check`
  - `POST /v1/templates/{id}/workspace/conflicts`
  - `POST /v1/templates/{id}/workspace/diff`
  - `POST /v1/templates/{id}/workspace/fixtures`
  - `POST /v1/templates/{id}/workspace/resources`
  - `POST /v1/templates/{id}/workspace/resources/{resourceId}/remove`
  - `POST /v1/templates/{id}/workspace/restore`
  - `POST /v1/templates/{id}/workspace/save`
  - `PUT /v1/templates/{id}/workspace/assets`
- Changed schemas:
  - `AddTemplateEntryPayload`
  - `CampaignEmailContent`
  - `CampaignEmailInput`
  - `CampaignFromInput`
  - `ContactEventReference`
  - `CreateTemplatePayload`
  - `EmailCampaignContent`
  - `EmailCampaignContentInput`
  - `EmailContent`
  - `EmailDispatchContent`
  - `EmailRecipient`
  - `EmailSender`
  - `JourneySendEmailConfig`
  - `NewsletterIssueCheckPayload`
  - `NewsletterIssueCreatePayload`
  - `NewsletterIssueDocument`
  - `NewsletterIssueListItem`
  - `NewsletterIssueRemovePayload`
  - `NewsletterIssueRenderPayload`
  - `NewsletterIssueUpdatePayload`
  - `ReplyToAddresses`
  - `SmsContent`
  - `SmsDispatchContent`
  - `StoredEmailContent`
  - `SubscribePayload`
  - `Template`
  - `TemplateFromDefaultInput`
  - `TemplateSummary`
  - `TrackingRecipientEmail`
  - `UpdateTemplatePayload`
  - `WhatsAppTemplateDispatch`
  - `WhatsAppTemplateSlugContent`


## v0.83.0

- 385 operations, 285 paths, 708 schemas, 41 webhook events.
- Breaking against v0.82.1.
- Changed operations:
  - `GET /v1/email/senders/{id}`
- Changed schemas:
  - `EmailSenderPage`


## v0.82.1

- 385 operations, 285 paths, 708 schemas, 41 webhook events.
- Compatible against v0.82.0.
- Added operations:
  - `POST /v1/templates/from-brief`
  - `POST /v1/templates/suggestions`


## v0.82.0

- 383 operations, 283 paths, 702 schemas, 41 webhook events.
- Breaking against v0.81.0.
- Changed schemas:
  - `WhoamiOrganization`


## v0.81.0

- 383 operations, 283 paths, 702 schemas, 41 webhook events.
- Breaking against v0.80.5.
- Changed schemas:
  - `MailboxNeedsYouItem`
  - `MailboxNonSendAction`
  - `MailboxSendAction`


## v0.80.5

- 383 operations, 283 paths, 701 schemas, 41 webhook events.
- Compatible against v0.80.4.


## v0.80.4

- 383 operations, 283 paths, 701 schemas, 41 webhook events.
- Compatible against v0.80.3.


## v0.80.3

- 383 operations, 283 paths, 701 schemas, 41 webhook events.
- Compatible against v0.80.2.


## v0.80.2

- 383 operations, 283 paths, 701 schemas, 41 webhook events.
- Compatible against v0.80.1.
- Added operations:
  - `DELETE /v1/namespaces/{id}/portal-links/{linkId}`
  - `GET /v1/namespaces/{id}/portal-links`
  - `POST /v1/namespaces/{id}/portal-links`


## v0.80.1

- 380 operations, 281 paths, 694 schemas, 41 webhook events.
- Compatible against v0.80.0.
- Added operations:
  - `POST /v1/organizations/members/invitations`


## v0.80.0

- 379 operations, 280 paths, 693 schemas, 41 webhook events.
- Breaking against v0.79.0.
- Changed schemas:
  - `MailboxNonSendAction`


## v0.79.0

- 379 operations, 280 paths, 692 schemas, 41 webhook events.
- Breaking against v0.78.0.
- Changed operations:
  - `PATCH /v1/email/domains/{id}/config`
- Changed schemas:
  - `EmailDomainDetailed`
  - `EmailDomainPage`


## v0.78.0

- 379 operations, 280 paths, 692 schemas, 41 webhook events.
- Breaking against v0.77.0.
- Changed schemas:
  - `MailboxChatDraft`
  - `MailboxEmailDraft`


## v0.77.0

- 379 operations, 280 paths, 692 schemas, 41 webhook events.
- Breaking against v0.76.0.
- Changed schemas:
  - `SuppressionEntry`


## v0.76.0

- 379 operations, 280 paths, 692 schemas, 41 webhook events.
- Breaking against v0.75.0.
- Changed schemas:
  - `TopicId`
- Changed webhook events:
  - `contact.resubscribed`
  - `contact.subscribed`
  - `contact.unsubscribed`


## v0.75.0

- 379 operations, 280 paths, 692 schemas, 41 webhook events.
- Breaking against v0.74.0.
- Changed schemas:
  - `TopicSetSubscriptionsResult`


## v0.74.0

- 379 operations, 280 paths, 692 schemas, 41 webhook events.
- Breaking against v0.73.0.
- Changed operations:
  - `POST /v1/contacts/imports`
  - `POST /v1/contacts/imports/plan`
- Changed schemas:
  - `Contact`


## v0.73.0

- 379 operations, 280 paths, 692 schemas, 41 webhook events.
- Breaking against v0.72.0.
- Changed schemas:
  - `Contact`


## v0.72.0

- 379 operations, 280 paths, 692 schemas, 41 webhook events.
- Breaking against v0.71.0.
- Changed schemas:
  - `Agent`
  - `AgentListItem`


## v0.71.0

- 379 operations, 280 paths, 691 schemas, 41 webhook events.
- Breaking against v0.70.0.
- Changed operations:
  - `POST /v1/media`
  - `POST /v1/media/{id}/complete`
  - `POST /v1/messages`
  - `POST /v1/messages/scheduled`


## v0.70.0

- 379 operations, 280 paths, 691 schemas, 41 webhook events.
- Breaking against v0.69.0.
- Changed operations:
  - `PATCH /v1/email/domains/{id}/config`
  - `PATCH /v1/organizations/current`
  - `POST /v1/email/senders`
- Changed schemas:
  - `CampaignEmailContent`
  - `CampaignEmailInput`
  - `CampaignFromInput`
  - `ContactEventReference`
  - `EmailContent`
  - `EmailDispatchContent`
  - `EmailRecipient`
  - `EmailSender`
  - `ReplyToAddresses`
  - `StoredEmailSendMessage`
  - `SubscribePayload`
  - `TrackingRecipientEmail`
  - `UpdateTemplatePayload`


## v0.69.0

- 379 operations, 280 paths, 687 schemas, 41 webhook events.
- Breaking against v0.68.0.
- Changed schemas:
  - `Mailbox`
  - `MailboxEmailEndpoint`
  - `MailboxSummary`


## v0.68.0

- 379 operations, 280 paths, 687 schemas, 41 webhook events.
- Breaking against v0.67.0.
- Added operations:
  - `DELETE /v1/templates/projects/{id}`
- Changed operations:
  - `DELETE /v1/templates/{id}`
  - `GET /v1/templates/{id}/repository`
  - `GET /v1/templates/{id}/workspace/history`
  - `PATCH /v1/templates/{id}/workspace`
  - `POST /v1/templates`
  - `POST /v1/templates/from-website`
  - `POST /v1/templates/{id}/publications`
  - `POST /v1/templates/{id}/repository/credentials`
  - `POST /v1/templates/{id}/workspace`
  - `POST /v1/templates/{id}/workspace/check`
  - `POST /v1/templates/{id}/workspace/conflicts`
  - `POST /v1/templates/{id}/workspace/diff`
  - `POST /v1/templates/{id}/workspace/fixtures`
  - `POST /v1/templates/{id}/workspace/resources`
  - `POST /v1/templates/{id}/workspace/resources/{resourceId}/remove`
  - `POST /v1/templates/{id}/workspace/restore`
  - `POST /v1/templates/{id}/workspace/save`
  - `PUT /v1/templates/{id}/workspace/assets`
- Changed schemas:
  - `CreateTemplatePayload`
  - `Template`
  - `TemplateFamilyMember`
  - `TemplateSummary`
  - `UpdateTemplatePayload`


## v0.67.0

- 378 operations, 279 paths, 686 schemas, 41 webhook events.
- Breaking against v0.66.0.
- Changed schemas:
  - `Conversation`
  - `ConversationSummary`
  - `ScheduledMessage`
- Added webhook events:
  - `email.sending.paused`
  - `email.sending.resumed`


## v0.66.0

- 378 operations, 279 paths, 686 schemas, 39 webhook events.
- Breaking against v0.65.0.
- Removed operations:
  - `DELETE /v1/mailboxes/{id}/policies/{policyId}`
  - `GET /v1/mailboxes/{id}/policies`
  - `GET /v1/mailboxes/{id}/policies/{policyId}`
  - `PATCH /v1/mailboxes/{id}/policies/{policyId}`
  - `POST /v1/mailboxes/{id}/policies`
- Added operations:
  - `DELETE /v1/policies/{kind}/{id}`
  - `GET /v1/policies/{kind}/{id}`
  - `POST /v1/agents/{id}/tests/rerun`
  - `PUT /v1/policies/{kind}/{id}`
- Changed operations:
  - `PATCH /v1/api-keys/{id}`
- Changed schemas:
  - `AgentDefinition`
  - `AgentIntegrationGrant`
  - `AgentMode`
  - `ApiKeyMailboxAccess`
  - `ApiKeyMailboxAccessUpdate`
  - `CreateAgentPayload`
  - `CreateMailboxGrantPayload`
  - `CreateMailboxPolicyPayload`
  - `DenyMailboxActionPayload`
  - `ExtensionInstallation`
  - `InstallExtensionPayload`
  - `MailboxActionDecision`
  - `MailboxGrant`
  - `MailboxNeedsYou`
  - `MailboxNeedsYouItem`
  - `MailboxPolicy`
  - `MailboxPolicyId`
  - `MailboxPolicyList`
  - `MailboxPolicyOutcomeKind`
  - `MailboxSendMode`
  - `UpdateMailboxGrantPayload`
  - `UpdateMailboxPolicyPayload`
- Changed webhook events:
  - `mailbox.action.pending_approval`
  - `mailbox.action.resolved`


## v0.65.0

- 379 operations, 279 paths, 676 schemas, 39 webhook events.
- Breaking against v0.64.0.
- Changed operations:
  - `GET /v1/mailboxes/threads`
  - `GET /v1/mailboxes/{id}/threads`


## v0.64.0

- 379 operations, 279 paths, 676 schemas, 39 webhook events.
- Breaking against v0.63.0.
- Changed operations:
  - `DELETE /v1/namespaces/{id}/resources/{type}/{resourceId}`
  - `POST /v1/namespaces/{id}/resources`


## v0.63.0

- 379 operations, 279 paths, 676 schemas, 39 webhook events.
- Breaking against v0.62.1.
- Changed schemas:
  - `Agent`
  - `AgentListItem`


## v0.62.1

- 379 operations, 279 paths, 676 schemas, 39 webhook events.
- Compatible against v0.62.0.


## v0.62.0

- 379 operations, 279 paths, 676 schemas, 39 webhook events.
- Breaking against v0.61.1.
- Changed schemas:
  - `WebhookStatsResponse`


## v0.61.1

- 379 operations, 279 paths, 676 schemas, 39 webhook events.
- Compatible against v0.61.0.


## v0.61.0

- 379 operations, 279 paths, 675 schemas, 39 webhook events.
- Breaking against v0.60.1.
- Added operations:
  - `GET /v1/agents/models`
  - `POST /v1/agents/{id}/continue-on-standard`
- Changed schemas:
  - `Agent`
  - `AgentDefinition`
  - `AgentListItem`
  - `AgentVersion`
  - `UpdateAgentPayload`


## v0.60.1

- 377 operations, 277 paths, 663 schemas, 39 webhook events.
- Compatible against v0.60.0.


## v0.60.0

- 377 operations, 277 paths, 663 schemas, 39 webhook events.
- Breaking against v0.59.0.
- Changed operations:
  - `GET /v1/analytics/channel-stats`
  - `GET /v1/analytics/delivery-metrics`
  - `GET /v1/analytics/hourly-distribution`
  - `GET /v1/analytics/stats`
  - `GET /v1/analytics/top-contacts`
  - `POST /v1/analytics/export`


## v0.59.0

- 377 operations, 277 paths, 662 schemas, 39 webhook events.
- Breaking against v0.58.0.
- Changed operations:
  - `GET /v1/analytics/channel-stats`
  - `GET /v1/analytics/delivery-metrics`
  - `GET /v1/analytics/hourly-distribution`
  - `GET /v1/analytics/stats`
  - `GET /v1/analytics/top-contacts`
  - `GET /v1/contacts/{id}/activity`
  - `GET /v1/conversations`
  - `GET /v1/messages`
  - `GET /v1/organizations/usage`
  - `GET /v1/templates`
  - `GET /v1/topics/check`
  - `GET /v1/topics/{id}/subscriptions`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/approve`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/cancel`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/retry`
  - `POST /v1/mailboxes/{id}/drafts/{draftId}/send`
  - `POST /v1/mailboxes/{id}/messages`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/forward`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/reply`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/reply-all`
  - `POST /v1/newsletters/{id}/issues/render`
  - `POST /v1/templates/{id}/workspace/fixtures`
  - `PUT /v1/contacts/{id}/identities/{identityId}/consent/{channel}`
- Changed schemas:
  - `CampaignContent`
  - `CampaignContentInput`
  - `ConversationChannels`
  - `CreateMailboxDraftPayload`
  - `DispatchSendMessagePayload`
  - `MailboxDraft`
  - `MailboxEndpoint`
  - `MailboxMessage`
  - `MailboxSendSnapshot`
  - `MailboxThread`
  - `NamespaceUsage`
  - `Organization`
  - `ReplyMailboxMessagePayload`
  - `SendMailboxMessagePayload`
  - `SendMessagePayload`
  - `StoredSendMessagePayload`
  - `Template`
  - `TopicSubscriptionCounts`


## v0.58.0

- 377 operations, 277 paths, 544 schemas, 39 webhook events.
- Breaking against v0.57.1.
- Changed operations:
  - `DELETE /v1/newsletters/{id}`
  - `DELETE /v1/newsletters/{id}/domains/{hostname}`
  - `GET /v1/agents`
  - `GET /v1/agents/{id}/versions`
  - `GET /v1/analytics/channel-stats`
  - `GET /v1/analytics/delivery-metrics`
  - `GET /v1/analytics/hourly-distribution`
  - `GET /v1/analytics/stats`
  - `GET /v1/analytics/top-contacts`
  - `GET /v1/api-keys`
  - `GET /v1/api-keys/{id}/activity`
  - `GET /v1/api-keys/{id}/stats`
  - `GET /v1/campaigns`
  - `GET /v1/campaigns/{id}/runs`
  - `GET /v1/campaigns/{id}/runs/{runId}/recipients`
  - `GET /v1/contact-groups`
  - `GET /v1/contact-groups/{id}/members`
  - `GET /v1/contacts`
  - `GET /v1/contacts/{id}/activity`
  - `GET /v1/contacts/{id}/events`
  - `GET /v1/contacts/{id}/groups`
  - `GET /v1/conversations`
  - `GET /v1/conversations/{id}/messages`
  - `GET /v1/email/blocks`
  - `GET /v1/email/blocks/logs`
  - `GET /v1/email/catch-all/stats`
  - `GET /v1/email/domains`
  - `GET /v1/email/forwarding`
  - `GET /v1/email/forwarding/logs`
  - `GET /v1/email/senders`
  - `GET /v1/email/stats`
  - `GET /v1/email/suppressions`
  - `GET /v1/extension-installations`
  - `GET /v1/extensions`
  - `GET /v1/extensions/{id}/versions`
  - `GET /v1/journeys`
  - `GET /v1/journeys/{id}/runs`
  - `GET /v1/mailboxes`
  - `GET /v1/mailboxes/drafts`
  - `GET /v1/mailboxes/needs-you`
  - `GET /v1/mailboxes/threads`
  - `GET /v1/mailboxes/{id}/actions`
  - `GET /v1/mailboxes/{id}/agent-activity`
  - `GET /v1/mailboxes/{id}/drafts`
  - `GET /v1/mailboxes/{id}/events`
  - `GET /v1/mailboxes/{id}/grants`
  - `GET /v1/mailboxes/{id}/quarantine`
  - `GET /v1/mailboxes/{id}/threads`
  - `GET /v1/mailboxes/{id}/threads/{threadId}/content`
  - `GET /v1/mailboxes/{id}/threads/{threadId}/messages`
  - `GET /v1/mailboxes/{id}/threads/{threadId}/notes`
  - `GET /v1/messages`
  - `GET /v1/messages/scheduled`
  - `GET /v1/messages/{id}/events`
  - `GET /v1/namespaces`
  - `GET /v1/namespaces/{id}/usage`
  - `GET /v1/newsletters`
  - `GET /v1/newsletters/{id}/domains`
  - `GET /v1/operations`
  - `GET /v1/organizations/usage`
  - `GET /v1/templates`
  - `GET /v1/templates/families`
  - `GET /v1/templates/{id}/input-contracts`
  - `GET /v1/topics`
  - `GET /v1/topics/check`
  - `GET /v1/topics/{id}/subscriptions`
  - `GET /v1/webhooks`
  - `GET /v1/webhooks/{id}/logs`
  - `GET /v1/webhooks/{id}/stats`
  - `PATCH /v1/newsletters/{id}`
  - `PATCH /v1/newsletters/{id}/issues`
  - `POST /v1/campaigns/{id}/runs`
  - `POST /v1/contacts/imports`
  - `POST /v1/events`
  - `POST /v1/events/batch`
  - `POST /v1/mailboxes/{id}/drafts/{draftId}/send`
  - `POST /v1/mailboxes/{id}/messages`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/forward`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/reply`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/reply-all`
  - `POST /v1/messages`
  - `POST /v1/messages/scheduled`
  - `POST /v1/newsletters`
  - `POST /v1/newsletters/{id}/domains`
  - `POST /v1/newsletters/{id}/issues`
  - `POST /v1/newsletters/{id}/issues/check`
  - `POST /v1/newsletters/{id}/issues/remove`
  - `POST /v1/newsletters/{id}/issues/render`
  - `POST /v1/newsletters/{id}/issues/save`
- Changed schemas:
  - `Cursor`
  - `PublicationDomainCursor`
  - `VersionCursor`


## v0.57.1

- 377 operations, 277 paths, 547 schemas, 39 webhook events.
- Compatible against v0.57.0.


## v0.57.0

- 377 operations, 277 paths, 547 schemas, 39 webhook events.
- Breaking against v0.56.0.
- Changed schemas:
  - `WebhookDeliveryPage`


## v0.56.0

- 377 operations, 277 paths, 547 schemas, 39 webhook events.
- Breaking against v0.55.0.
- Changed operations:
  - `POST /v1/organizations`
- Changed schemas:
  - `Organization`


## v0.55.0

- 377 operations, 277 paths, 547 schemas, 39 webhook events.
- Breaking against v0.54.0.
- Changed operations:
  - `GET /v1/templates/{id}/repository`
  - `POST /v1/templates/{id}/repository/credentials`


## v0.54.0

- 377 operations, 277 paths, 547 schemas, 39 webhook events.
- Breaking against v0.53.1.
- Changed schemas:
  - `Organization`


## v0.53.1

- 377 operations, 277 paths, 547 schemas, 39 webhook events.
- Compatible against v0.53.0.


## v0.53.0

- 377 operations, 277 paths, 547 schemas, 39 webhook events.
- Breaking against v0.52.0.
- Changed operations:
  - `GET /v1/email/catch-all/config`
- Changed schemas:
  - `EmailDomainDetailed`
  - `EmailDomainPage`


## v0.52.0

- 377 operations, 277 paths, 547 schemas, 39 webhook events.
- Breaking against v0.51.0.
- Changed schemas:
  - `Organization`


## v0.51.0

- 377 operations, 277 paths, 547 schemas, 39 webhook events.
- Breaking against v0.50.0.
- Changed operations:
  - `POST /v1/campaigns/{id}/runs`


## v0.50.0

- 377 operations, 277 paths, 546 schemas, 39 webhook events.
- Breaking against v0.49.1.
- Changed operations:
  - `POST /v1/campaigns/{id}/runs`
  - `POST /v1/campaigns/{id}/runs/{runId}/resume`


## v0.49.1

- 377 operations, 277 paths, 546 schemas, 39 webhook events.
- Compatible against v0.49.0.


## v0.49.0

- 377 operations, 277 paths, 546 schemas, 39 webhook events.
- Breaking against v0.48.1.
- Changed operations:
  - `PATCH /v1/campaigns/{id}`
  - `PATCH /v1/contact-groups/{id}`
  - `PATCH /v1/contacts/{id}`
  - `PATCH /v1/organizations/current`
  - `POST /v1/campaigns`
  - `POST /v1/contact-groups`
  - `POST /v1/contacts`
  - `POST /v1/contacts/find-or-create`
  - `POST /v1/email/senders`
  - `POST /v1/organizations`
- Changed schemas:
  - `CampaignContentInput`
  - `CreateMailboxEndpointPayload`
  - `CreateMailboxLabelPayload`
  - `CreateMailboxPayload`
  - `EmailRecipient`
  - `EmailSender`
  - `NewsletterCreatePayload`
  - `ScheduledMessage`
  - `SubscribePayload`
  - `TopicCreatePayload`
  - `TopicUpdatePayload`
  - `UpdateMailboxEndpointPayload`
  - `UpdateMailboxLabelPayload`
  - `UpdateMailboxPayload`


## v0.48.1

- 377 operations, 277 paths, 543 schemas, 39 webhook events.
- Compatible against v0.48.0.
- Added operations:
  - `GET /v1/mailboxes/drafts`


## v0.48.0

- 376 operations, 276 paths, 541 schemas, 39 webhook events.
- Breaking against v0.47.1.
- Added operations:
  - `GET /v1/mailboxes/needs-you`
  - `GET /v1/mailboxes/threads`
  - `GET /v1/organizations/personal-mailboxes/address-options`
  - `GET /v1/organizations/personal-mailboxes/assignments`
  - `POST /v1/organizations/members/{userId}/personal-mailbox`
- Changed schemas:
  - `Mailbox`
  - `MailboxSummary`
  - `MailboxThread`
  - `MailboxThreadState`
  - `MailboxThreadSummary`


## v0.47.1

- 371 operations, 271 paths, 535 schemas, 39 webhook events.
- Compatible against v0.47.0.


## v0.47.0

- 371 operations, 271 paths, 535 schemas, 39 webhook events.
- Breaking against v0.46.0.
- Removed operations:
  - `DELETE /v1/topics/{id}/publication/domains/{hostname}`
  - `GET /v1/topics/{id}/issues`
  - `GET /v1/topics/{id}/issues/document`
  - `GET /v1/topics/{id}/issues/head`
  - `GET /v1/topics/{id}/issues/history`
  - `GET /v1/topics/{id}/issues/workspace`
  - `GET /v1/topics/{id}/publication/domains/{hostname}`
  - `PATCH /v1/topics/{id}/issues`
  - `POST /v1/topics/{id}/issues`
  - `POST /v1/topics/{id}/issues/check`
  - `POST /v1/topics/{id}/issues/remove`
  - `POST /v1/topics/{id}/issues/render`
  - `POST /v1/topics/{id}/issues/save`
  - `POST /v1/topics/{id}/publication/domains`
- Added operations:
  - `DELETE /v1/newsletters/{id}`
  - `DELETE /v1/newsletters/{id}/domains/{hostname}`
  - `GET /v1/newsletters`
  - `GET /v1/newsletters/{id}`
  - `GET /v1/newsletters/{id}/domains`
  - `GET /v1/newsletters/{id}/domains/{hostname}`
  - `GET /v1/newsletters/{id}/issues`
  - `GET /v1/newsletters/{id}/issues/document`
  - `GET /v1/newsletters/{id}/issues/head`
  - `GET /v1/newsletters/{id}/issues/history`
  - `GET /v1/newsletters/{id}/issues/workspace`
  - `PATCH /v1/newsletters/{id}`
  - `PATCH /v1/newsletters/{id}/issues`
  - `POST /v1/newsletters`
  - `POST /v1/newsletters/{id}/domains`
  - `POST /v1/newsletters/{id}/issues`
  - `POST /v1/newsletters/{id}/issues/check`
  - `POST /v1/newsletters/{id}/issues/remove`
  - `POST /v1/newsletters/{id}/issues/render`
  - `POST /v1/newsletters/{id}/issues/save`
- Changed schemas:
  - `Topic`
  - `TopicCreatePayload`
  - `TopicIssueCheckPayload`
  - `TopicIssueCreatePayload`
  - `TopicIssueDocument`
  - `TopicIssueList`
  - `TopicIssueListItem`
  - `TopicIssueRemovePayload`
  - `TopicIssueRenderPayload`
  - `TopicIssueSavePayload`
  - `TopicIssueSend`
  - `TopicIssueUpdatePayload`
  - `TopicUpdatePayload`


## v0.46.0

- 365 operations, 269 paths, 529 schemas, 39 webhook events.
- Breaking against v0.45.1.
- Changed operations:
  - `PATCH /v1/templates/{id}/workspace`
  - `POST /v1/campaigns/{id}/runs`
  - `POST /v1/contacts/imports`
  - `POST /v1/messages/scheduled`
  - `POST /v1/templates/{id}/workspace/conflicts`
  - `POST /v1/templates/{id}/workspace/resources`
  - `POST /v1/templates/{id}/workspace/resources/{resourceId}/remove`
  - `POST /v1/templates/{id}/workspace/restore`
  - `POST /v1/templates/{id}/workspace/save`
  - `PUT /v1/templates/{id}/workspace/assets`
- Changed schemas:
  - `CreateEventPayload`
  - `CreateTemplateFromWebsitePayload`
  - `CreateTemplatePayload`


## v0.45.1

- 365 operations, 269 paths, 529 schemas, 39 webhook events.
- Compatible against v0.45.0.


## v0.45.0

- 365 operations, 269 paths, 529 schemas, 39 webhook events.
- Breaking against v0.44.0.
- Changed schemas:
  - `AgentDefinition`
  - `AgentIntegrationReference`
  - `CreateAgentPayload`


## v0.44.0

- 365 operations, 269 paths, 527 schemas, 39 webhook events.
- Breaking against v0.43.0.
- Changed operations:
  - `DELETE /v1/topics/{id}/forms/{formId}`
  - `GET /v1/topics/{id}/forms`
  - `GET /v1/topics/{id}/forms/{formId}`
  - `PATCH /v1/topics/{id}/forms/{formId}`
  - `POST /v1/contacts/imports`
  - `POST /v1/contacts/imports/plan`
  - `POST /v1/topics/{id}/forms`


## v0.43.0

- 365 operations, 269 paths, 527 schemas, 39 webhook events.
- Breaking against v0.42.0.
- Changed operations:
  - `GET /v1/contact-groups`
  - `PATCH /v1/contact-groups/{id}`
  - `PATCH /v1/contacts/{id}`
  - `PATCH /v1/conversations/{id}`
  - `PATCH /v1/custom-fields/{id}`
  - `PATCH /v1/email/blocks/{id}`
  - `PATCH /v1/email/domains/{id}/config`
  - `PATCH /v1/email/forwarding/{id}`
  - `PATCH /v1/organizations/current`
  - `POST /v1/contact-groups`
  - `POST /v1/contacts`
  - `POST /v1/contacts/find-or-create`
  - `POST /v1/conversations`
  - `POST /v1/custom-fields`
  - `POST /v1/email/forwarding`
  - `POST /v1/email/senders`
- Changed schemas:
  - `AddTemplateEntryPayload`
  - `CampaignConversationRef`
  - `CampaignEmailContent`
  - `CampaignEmailInput`
  - `CampaignReplyMailbox`
  - `ContactProfileUpdate`
  - `CreateMailboxLabelPayload`
  - `CreateMailboxNotePayload`
  - `CreateTemplatePayload`
  - `DispatchSendMessagePayload`
  - `EmailBccRecipients`
  - `EmailCcRecipients`
  - `EmailContent`
  - `EmailDispatchContent`
  - `EmailRecipient`
  - `EmailSendMessagePayload`
  - `MailboxMetadata`
  - `MailboxMetadataPatch`
  - `ReplyToAddresses`
  - `SendMessagePayload`
  - `TopicCreatePayload`
  - `TopicFormUpdatePayload`
  - `TopicUpdatePayload`
  - `UpdateMailboxDraftPayload`
  - `UpdateMailboxEndpointPayload`
  - `UpdateMailboxLabelPayload`
  - `UpdateMailboxNotePayload`
  - `UpdateMailboxPolicyPayload`
  - `UpdateMailboxThreadPayload`
  - `UpdateTemplatePayload`
  - `UpdateWebhookPayload`
  - `UpgradeExtensionPayload`
- Changed webhook events:
  - `contact.created`
  - `contact.deleted`
  - `contact.updated`
  - `conversation.archived`
  - `conversation.created`
  - `conversation.updated`


## v0.42.0

- 365 operations, 269 paths, 527 schemas, 39 webhook events.
- Breaking against v0.41.0.
- Added operations:
  - `DELETE /v1/topics/{id}/publication/domains/{hostname}`
  - `GET /v1/topics/{id}/issues`
  - `GET /v1/topics/{id}/issues/document`
  - `GET /v1/topics/{id}/issues/head`
  - `GET /v1/topics/{id}/issues/history`
  - `GET /v1/topics/{id}/issues/workspace`
  - `GET /v1/topics/{id}/publication/domains/{hostname}`
  - `PATCH /v1/topics/{id}/issues`
  - `POST /v1/topics/{id}/issues`
  - `POST /v1/topics/{id}/issues/check`
  - `POST /v1/topics/{id}/issues/remove`
  - `POST /v1/topics/{id}/issues/render`
  - `POST /v1/topics/{id}/issues/save`
  - `POST /v1/topics/{id}/publication/domains`
- Changed operations:
  - `GET /v1/templates/{id}/publications/{publicationId}`
  - `POST /v1/campaigns/preview`
  - `POST /v1/templates/{id}/publications`
  - `POST /v1/templates/{id}/workspace/check`
  - `POST /v1/templates/{id}/workspace/fixtures`
- Changed schemas:
  - `Topic`


## v0.41.0

- 351 operations, 258 paths, 517 schemas, 39 webhook events.
- Breaking against v0.40.0.
- Changed schemas:
  - `AgentApprovalPolicy`
  - `AgentDefinition`
  - `CreateAgentPayload`


## v0.40.0

- 351 operations, 258 paths, 518 schemas, 39 webhook events.
- Breaking against v0.39.0.
- Changed operations:
  - `GET /v1/organizations/usage`


## v0.39.0

- 351 operations, 258 paths, 518 schemas, 39 webhook events.
- Breaking against v0.38.0.
- Changed schemas:
  - `ConversationContacts`


## v0.38.0

- 351 operations, 258 paths, 518 schemas, 39 webhook events.
- Breaking against v0.37.0.


## v0.37.0

- 351 operations, 258 paths, 517 schemas, 39 webhook events.
- Breaking against v0.36.1.


## v0.36.1

- 351 operations, 258 paths, 517 schemas, 39 webhook events.
- Compatible against v0.36.0.


## v0.36.0

- 351 operations, 258 paths, 517 schemas, 39 webhook events.
- Breaking against v0.35.1.
- Removed operations:
  - `DELETE /v1/unsubscribe-groups/{id}`
  - `DELETE /v1/unsubscribe-groups/{id}/members`
  - `GET /v1/unsubscribe-groups`
  - `GET /v1/unsubscribe-groups/check`
  - `GET /v1/unsubscribe-groups/{id}/members`
  - `PATCH /v1/unsubscribe-groups/{id}`
  - `POST /v1/contacts/bulk-import`
  - `POST /v1/unsubscribe-groups`
  - `POST /v1/unsubscribe-groups/{id}/default`
  - `POST /v1/unsubscribe-groups/{id}/members`
- Added operations:
  - `DELETE /v1/topics/{id}`
  - `DELETE /v1/topics/{id}/forms/{formId}`
  - `GET /v1/campaigns/{id}/runs/{runId}/report`
  - `GET /v1/contacts/imports/{id}`
  - `GET /v1/topics`
  - `GET /v1/topics/check`
  - `GET /v1/topics/{id}`
  - `GET /v1/topics/{id}/forms`
  - `GET /v1/topics/{id}/forms/{formId}`
  - `GET /v1/topics/{id}/subscriptions`
  - `PATCH /v1/topics/{id}`
  - `PATCH /v1/topics/{id}/forms/{formId}`
  - `POST /v1/campaigns/preview`
  - `POST /v1/campaigns/test-send`
  - `POST /v1/contacts/imports`
  - `POST /v1/contacts/imports/plan`
  - `POST /v1/topics`
  - `POST /v1/topics/{id}/default`
  - `POST /v1/topics/{id}/forms`
  - `POST /v1/topics/{id}/subscriptions`
- Changed schemas:
  - `CampaignAudience`
  - `CampaignContent`
  - `CampaignContentInput`
  - `CampaignPolicy`
  - `Contact`
  - `EmailContent`
  - `EmailDispatchContent`
  - `SkippedRecipient`
  - `SubscribePayload`
  - `UnsubscribeGroupList`
  - `UnsubscribeGroupMemberByContact`
  - `UnsubscribeGroupMemberByEmail`
  - `UnsubscribeGroupMemberByPhone`
  - `UnsubscribeGroupMemberId`
  - `UnsubscribeGroupMemberPage`
  - `UnsubscribeGroupMemberRef`
  - `UnsubscribeId`
- Changed webhook events:
  - `contact.resubscribed`
  - `contact.subscribed`
  - `contact.unsubscribed`


## v0.35.1

- 341 operations, 251 paths, 495 schemas, 39 webhook events.
- Compatible against v0.35.0.


## v0.35.0

- 341 operations, 251 paths, 494 schemas, 39 webhook events.
- Breaking against v0.34.0.


## v0.34.0

- 341 operations, 251 paths, 494 schemas, 39 webhook events.
- Breaking against v0.33.0.
- Added operations:
  - `DELETE /v1/agents/{id}`
  - `GET /v1/agents`
  - `GET /v1/agents/{id}`
  - `GET /v1/agents/{id}/versions`
  - `GET /v1/agents/{id}/versions/{version}`
  - `PATCH /v1/agents/{id}`
  - `POST /v1/agents`
  - `POST /v1/agents/{id}/publish`
  - `PUT /v1/agents/{id}/draft`
- Changed schemas:
  - `MailboxNonSendAction`
- Added webhook events:
  - `mailbox.message.delivered`
  - `mailbox.message.failed`
  - `mailbox.message.read`
- Changed webhook events:
  - `mailbox.action.pending_approval`


## v0.33.0

- 332 operations, 245 paths, 469 schemas, 36 webhook events.
- Breaking against v0.32.1.
- Changed schemas:
  - `CustomTrackingStatus`


## v0.32.1

- 332 operations, 245 paths, 469 schemas, 36 webhook events.
- Compatible against v0.32.0.


## v0.32.0

- 332 operations, 245 paths, 469 schemas, 36 webhook events.
- Breaking against v0.31.0.
- Changed schemas:
  - `Template`


## v0.31.0

- 332 operations, 245 paths, 468 schemas, 36 webhook events.
- Breaking against v0.30.0.


## v0.30.0

- 332 operations, 245 paths, 467 schemas, 36 webhook events.
- Breaking against v0.29.0.


## v0.29.0

- 332 operations, 245 paths, 467 schemas, 36 webhook events.
- Breaking against v0.28.0.
- Added operations:
  - `POST /v1/organizations/current/avatar-upload`
- Changed schemas:
  - `Organization`


## v0.28.0

- 331 operations, 244 paths, 467 schemas, 36 webhook events.
- Breaking against v0.27.0.


## v0.27.0

- 331 operations, 244 paths, 467 schemas, 36 webhook events.
- Breaking against v0.26.0.
- Changed schemas:
  - `BrandFooterBlock`
  - `BrandRenderedFooter`


## v0.26.0

- 331 operations, 244 paths, 468 schemas, 36 webhook events.
- Breaking against v0.25.0.


## v0.25.0

- 331 operations, 244 paths, 468 schemas, 36 webhook events.
- Breaking against v0.24.4.
- Changed schemas:
  - `AttachmentList`
  - `BatchEventsResult`
  - `BlockPage`
  - `BulkUpdateResult`
  - `ContactGroupPage`
  - `Conversation`
  - `ConversationSummary`
  - `CustomFieldList`
  - `DeliverabilityFacts`
  - `EmailDomainDetailed`
  - `EmailDomainProvisioningExecution`
  - `EmailDomainVerification`
  - `ExtensionBundle`
  - `ExtensionRun`
  - `ExtensionRunSummary`
  - `ForwardingRuleList`
  - `IdentityClearanceStatus`
  - `Journey`
  - `JourneyListItem`
  - `JourneyNodeStats`
  - `JourneyRun`
  - `JourneyRunCounts`
  - `JourneyRunDetail`
  - `JourneyStats`
  - `JourneyVersion`
  - `MailboxAgentActivity`
  - `MailboxFolderCount`
  - `MailboxMessage`
  - `MailboxSendSnapshot`
  - `MailboxThread`
  - `MailboxThreadSummary`
  - `OnboardingReviewStatus`
  - `ReapplyOnboardingReviewInput`
  - `ReceivingStatus`
  - `RespondToOnboardingInformationRequestInput`
  - `SendsSeries`
  - `SuppressionCounts`
  - `Template`
  - `TemplateInputContractPage`
  - `TemplateSummary`
  - `UnsubscribeGroupList`
  - `ValidateEmailResponse`
  - `WebhookDailyDeliveries`
  - `WebhookDeliveryCounts`
  - `WebhookDeliveryPage`
  - `WebhookStatsResponse`
- Changed webhook events:
  - `domain.updated`
  - `flow.registration.updated`
  - `journey.webhook`


## v0.24.4

- 331 operations, 244 paths, 468 schemas, 36 webhook events.
- Compatible against v0.24.3.


## v0.24.3

- 331 operations, 244 paths, 468 schemas, 36 webhook events.
- Compatible against v0.24.2.
- Added webhook events:
  - `flow.registration.updated`
  - `message.read`
  - `template.registration.updated`
  - `whatsapp.number.connected`


## v0.24.2

- 331 operations, 244 paths, 468 schemas, 32 webhook events.
- Compatible against v0.24.1.


## v0.24.1

- 331 operations, 244 paths, 468 schemas, 32 webhook events.
- Compatible against v0.24.0.
- Added operations:
  - `POST /v1/templates/from-website`


## v0.24.0

- 330 operations, 243 paths, 466 schemas, 32 webhook events.
- Breaking against v0.23.0.
- Removed operations:
  - `POST /v1/webhooks/{id}/secret/reveal`
- Changed schemas:
  - `WebhookSecretHint`


## v0.23.0

- 331 operations, 244 paths, 466 schemas, 32 webhook events.
- Breaking against v0.22.0.
- Added operations:
  - `GET /v1/webhooks/{id}/secret`
  - `POST /v1/webhooks/{id}/secret/reveal`
- Changed schemas:
  - `ApiKey`
  - `ApiKeyWithSecret`


## v0.22.0

- 329 operations, 242 paths, 465 schemas, 32 webhook events.
- Breaking against v0.21.0.
- Changed schemas:
  - `CampaignLatestRun`
  - `CampaignRun`
  - `JourneyRun`
  - `JourneyRunDetail`


## v0.21.0

- 329 operations, 242 paths, 465 schemas, 32 webhook events.
- Breaking against v0.20.2.
- Changed schemas:
  - `Template`
  - `TemplateSummary`


## v0.20.2

- 329 operations, 242 paths, 465 schemas, 32 webhook events.
- Compatible against v0.20.1.


## v0.20.1

- 329 operations, 242 paths, 465 schemas, 32 webhook events.
- Compatible against v0.20.0.
- Added webhook events:
  - `contact.consent_changed`
  - `contact.created`
  - `contact.deleted`
  - `contact.resubscribed`
  - `contact.subscribed`
  - `contact.unsubscribed`
  - `contact.updated`
  - `conversation.archived`
  - `conversation.created`
  - `conversation.updated`
  - `domain.updated`
  - `domain.warming.updated`
  - `journey.webhook`
  - `mailbox.action.pending_approval`
  - `mailbox.action.resolved`
  - `mailbox.message.discarded`
  - `mailbox.message.quarantined`
  - `mailbox.message.received`
  - `mailbox.message.released`
  - `mailbox.message.sent`
  - `message.bounced`
  - `message.clicked`
  - `message.complained`
  - `message.delivered`
  - `message.failed`
  - `message.opened`
  - `message.received`
  - `message.sent`
  - `webhook.created`
  - `webhook.deleted`
  - `webhook.test`
  - `webhook.updated`


## v0.20.0

- The OpenAPI document Samva SDK `samva@0.20.0` was generated from: 329 operations, 242 paths, 465 schemas.
- Breaking against v0.19.0.
- Added operations:
  - `DELETE /v1/namespaces/{id}/resources/{type}/{resourceId}`
  - `GET /v1/namespaces/{id}/usage`
  - `POST /v1/namespaces/{id}/resources`
- Changed schemas:
  - `ApiKeyAccess`
  - `CampaignRecipientPage`
  - `CampaignRun`
  - `Contact`
  - `ContactSummary`
  - `EmailDomainDetailed`
  - `EmailDomainPage`
  - `EmailSenderPage`
  - `MailboxChannelUnsupportedError`
  - `Template`
  - `TemplateSummary`


## v0.19.0

- The OpenAPI document Samva SDK `samva@0.19.0` was generated from: 326 operations, 239 paths, 461 schemas.
- Breaking against v0.18.0.
- Added operations:
  - `PUT /v1/contacts/{id}/identities/{identityId}/consent/{channel}`
- Changed schemas:
  - `ContactIdentity`
  - `ContactIdentityInput`
  - `ConversationContact`
  - `MailboxNonSendAction`
  - `MailboxSendAction`
  - `MessageDelivery`
  - `Organization`
  - `UnsubscribeGroupMemberPage`
  - `UpdateWebhookPayload`
  - `UpgradeExtensionPayload`


## v0.18.0

- The OpenAPI document Samva SDK `samva@0.18.0` was generated from: 325 operations, 238 paths, 450 schemas.
- Breaking against 2026-08-31.1.
- Removed operations:
  - `DELETE /v1/api-keys/{id}`
  - `DELETE /v1/api-keys/{id}/remove`
  - `DELETE /v1/campaigns/{id}`
  - `DELETE /v1/email/domains/{id}/default-sender`
  - `DELETE /v1/email/domains/{id}/provisioning/connections/{connectionId}`
  - `DELETE /v1/media/{mediaId}`
  - `DELETE /v1/templates/families/{familyId}`
  - `DELETE /v1/templates/families/{familyId}/members/{templateId}`
  - `GET /v1/design`
  - `GET /v1/email/domains/{id}/provisioning`
  - `GET /v1/media/{mediaId}`
  - `GET /v1/media/{mediaId}/url`
  - `GET /v1/operations/{operationId}`
  - `GET /v1/template-documents/{templateId}`
  - `GET /v1/template-documents/{templateId}/versions`
  - `GET /v1/templates/dashboard`
  - `GET /v1/templates/families/{familyId}`
  - `GET /v1/webhooks/{webhookId}/logs`
  - `GET /v1/webhooks/{webhookId}/stats`
  - `PATCH /v1/templates/families/{familyId}`
  - `POST /v1/email/catch-all/disable`
  - `POST /v1/email/catch-all/enable`
  - `POST /v1/email/domains/{id}/provisioning/authorizations`
  - `POST /v1/email/domains/{id}/provisioning/cleanup-plans`
  - `POST /v1/email/domains/{id}/provisioning/cleanup-plans/{attemptId}/apply`
  - `POST /v1/email/domains/{id}/provisioning/cleanup-plans/{attemptId}/authorize`
  - `POST /v1/email/domains/{id}/provisioning/connections`
  - `POST /v1/email/domains/{id}/provisioning/connections/existing`
  - `POST /v1/email/domains/{id}/provisioning/plans`
  - `POST /v1/email/domains/{id}/provisioning/plans/{attemptId}/apply`
  - `POST /v1/email/domains/{id}/provisioning/plans/{attemptId}/authorize`
  - `POST /v1/email/domains/{id}/receiving`
  - `POST /v1/email/domains/{id}/verification`
  - `POST /v1/email/provisioning/authorizations/complete`
  - `POST /v1/media/{mediaId}/complete`
  - `POST /v1/operations/{operationId}/retry`
  - `POST /v1/organizations/bootstrap`
  - `POST /v1/template-documents/bootstrap`
  - `POST /v1/template-documents/{templateId}/agent-admission`
  - `POST /v1/template-documents/{templateId}/agent-conversation/clear-completion`
  - `POST /v1/template-documents/{templateId}/agent-proposals/apply`
  - `POST /v1/template-documents/{templateId}/publish`
  - `POST /v1/template-documents/{templateId}/render`
  - `POST /v1/template-documents/{templateId}/save`
  - `POST /v1/template-documents/{templateId}/send`
  - `POST /v1/template-documents/{templateId}/send-test`
  - `POST /v1/template-documents/{templateId}/source`
  - `POST /v1/template-documents/{templateId}/spam-check`
  - `POST /v1/template-documents/{templateId}/unpublish`
  - `POST /v1/template-documents/{templateId}/versions/{versionId}/restore`
  - `POST /v1/templates/families/{familyId}/channels/{channel}`
  - `POST /v1/templates/families/{familyId}/members/{templateId}`
  - `POST /v1/templates/{id}/approve`
  - `POST /v1/webhooks/{webhookId}/deliveries/{deliveryId}/redeliver`
  - `POST /v1/webhooks/{webhookId}/rotate-secret`
  - `PUT /v1/design`
  - `PUT /v1/email/domains/{id}/default-sender`
- Added operations:
  - `DELETE /v1/attachments/{id}`
  - `DELETE /v1/brands/{slug}`
  - `DELETE /v1/contact-groups/{id}`
  - `DELETE /v1/contact-groups/{id}/members`
  - `DELETE /v1/contacts/{id}/identities/{identityId}`
  - `DELETE /v1/contacts/{id}/tags`
  - `DELETE /v1/conversations/{id}/categories`
  - `DELETE /v1/conversations/{id}/channels`
  - `DELETE /v1/conversations/{id}/tags`
  - `DELETE /v1/custom-fields/{id}`
  - `DELETE /v1/email/domains/{id}/warming/batches/{batchId}`
  - `DELETE /v1/extension-installations/{id}`
  - `DELETE /v1/journeys/{id}`
  - `DELETE /v1/mailboxes/{id}`
  - `DELETE /v1/mailboxes/{id}/drafts/{draftId}`
  - `DELETE /v1/mailboxes/{id}/endpoints/{endpointId}`
  - `DELETE /v1/mailboxes/{id}/grants/{grantId}`
  - `DELETE /v1/mailboxes/{id}/labels/{labelId}`
  - `DELETE /v1/mailboxes/{id}/policies/{policyId}`
  - `DELETE /v1/mailboxes/{id}/threads/{threadId}/labels`
  - `DELETE /v1/mailboxes/{id}/threads/{threadId}/notes/{noteId}`
  - `DELETE /v1/media/{id}`
  - `DELETE /v1/namespaces/{id}`
  - `DELETE /v1/templates/families/{id}`
  - `DELETE /v1/templates/families/{id}/members/{templateId}`
  - `DELETE /v1/unsubscribe-groups/{id}`
  - `DELETE /v1/unsubscribe-groups/{id}/members`
  - `GET /v1/analytics/channel-stats`
  - `GET /v1/analytics/delivery-metrics`
  - `GET /v1/analytics/hourly-distribution`
  - `GET /v1/analytics/stats`
  - `GET /v1/analytics/top-contacts`
  - `GET /v1/attachments`
  - `GET /v1/attachments/{id}`
  - `GET /v1/attachments/{id}/download-url`
  - `GET /v1/brands`
  - `GET /v1/brands/{slug}`
  - `GET /v1/contact-groups`
  - `GET /v1/contact-groups/{id}`
  - `GET /v1/contact-groups/{id}/members`
  - `GET /v1/contacts/{id}/events`
  - `GET /v1/custom-fields`
  - `GET /v1/email/domains/{id}/receiving-status`
  - `GET /v1/email/domains/{id}/warming`
  - `GET /v1/email/onboarding-review`
  - `GET /v1/email/senders/{id}`
  - `GET /v1/email/suppressions/counts`
  - `GET /v1/extension-installations`
  - `GET /v1/extension-installations/{id}`
  - `GET /v1/extension-installations/{id}/runs`
  - `GET /v1/extension-installations/{id}/runs/{runId}`
  - `GET /v1/extensions`
  - `GET /v1/extensions/{id}`
  - `GET /v1/extensions/{id}/versions`
  - `GET /v1/extensions/{id}/versions/{versionId}`
  - `GET /v1/journeys`
  - `GET /v1/journeys/{id}`
  - `GET /v1/journeys/{id}/runs`
  - `GET /v1/journeys/{id}/runs/{runId}`
  - `GET /v1/journeys/{id}/stats`
  - `GET /v1/journeys/{id}/versions/{version}`
  - `GET /v1/mailboxes`
  - `GET /v1/mailboxes/{id}`
  - `GET /v1/mailboxes/{id}/actions`
  - `GET /v1/mailboxes/{id}/actions/{actionId}`
  - `GET /v1/mailboxes/{id}/agent-activity`
  - `GET /v1/mailboxes/{id}/drafts`
  - `GET /v1/mailboxes/{id}/drafts/{draftId}`
  - `GET /v1/mailboxes/{id}/events`
  - `GET /v1/mailboxes/{id}/folders`
  - `GET /v1/mailboxes/{id}/grants`
  - `GET /v1/mailboxes/{id}/labels`
  - `GET /v1/mailboxes/{id}/messages/{messageId}`
  - `GET /v1/mailboxes/{id}/messages/{messageId}/attachments/{attachmentId}`
  - `GET /v1/mailboxes/{id}/messages/{messageId}/raw`
  - `GET /v1/mailboxes/{id}/policies`
  - `GET /v1/mailboxes/{id}/policies/{policyId}`
  - `GET /v1/mailboxes/{id}/quarantine`
  - `GET /v1/mailboxes/{id}/threads`
  - `GET /v1/mailboxes/{id}/threads/{threadId}`
  - `GET /v1/mailboxes/{id}/threads/{threadId}/content`
  - `GET /v1/mailboxes/{id}/threads/{threadId}/messages`
  - `GET /v1/mailboxes/{id}/threads/{threadId}/notes`
  - `GET /v1/media/{id}`
  - `GET /v1/media/{id}/url`
  - `GET /v1/messages/{id}/content`
  - `GET /v1/messages/{id}/deliveries`
  - `GET /v1/namespaces`
  - `GET /v1/namespaces/{id}`
  - `GET /v1/operations/{id}`
  - `GET /v1/organizations/current/profile`
  - `GET /v1/organizations/trust-tier`
  - `GET /v1/templates/families/{id}`
  - `GET /v1/templates/{id}/input-contracts`
  - `GET /v1/templates/{id}/input-contracts/{inputContractId}`
  - `GET /v1/templates/{id}/publications/{publicationId}`
  - `GET /v1/templates/{id}/repository`
  - `GET /v1/templates/{id}/workspace/history`
  - `GET /v1/unsubscribe-groups`
  - `GET /v1/unsubscribe-groups/check`
  - `GET /v1/unsubscribe-groups/{id}/members`
  - `GET /v1/webhooks/{id}/logs`
  - `GET /v1/webhooks/{id}/stats`
  - `GET /v1/whoami`
  - `PATCH /v1/brands/{slug}`
  - `PATCH /v1/contact-groups/{id}`
  - `PATCH /v1/custom-fields/{id}`
  - `PATCH /v1/email/domains/{id}/warming/policy`
  - `PATCH /v1/journeys/{id}`
  - `PATCH /v1/mailboxes/{id}`
  - `PATCH /v1/mailboxes/{id}/drafts/{draftId}`
  - `PATCH /v1/mailboxes/{id}/endpoints/{endpointId}`
  - `PATCH /v1/mailboxes/{id}/grants/{grantId}`
  - `PATCH /v1/mailboxes/{id}/labels/{labelId}`
  - `PATCH /v1/mailboxes/{id}/policies/{policyId}`
  - `PATCH /v1/mailboxes/{id}/threads/{threadId}`
  - `PATCH /v1/mailboxes/{id}/threads/{threadId}/notes/{noteId}`
  - `PATCH /v1/namespaces/{id}`
  - `PATCH /v1/templates/families/{id}`
  - `PATCH /v1/templates/{id}/workspace`
  - `PATCH /v1/unsubscribe-groups/{id}`
  - `POST /v1/analytics/export`
  - `POST /v1/api-keys/{id}/revoke`
  - `POST /v1/brands`
  - `POST /v1/brands/{slug}/default`
  - `POST /v1/campaigns/{id}/archive`
  - `POST /v1/contact-groups`
  - `POST /v1/contact-groups/preview`
  - `POST /v1/contact-groups/{id}/evaluate`
  - `POST /v1/contact-groups/{id}/members`
  - `POST /v1/contacts/{id}/identities`
  - `POST /v1/contacts/{id}/tags`
  - `POST /v1/conversations/{id}/categories`
  - `POST /v1/conversations/{id}/channels`
  - `POST /v1/conversations/{id}/tags`
  - `POST /v1/custom-fields`
  - `POST /v1/email/domains/{id}/custom-tracking/recheck`
  - `POST /v1/email/domains/{id}/disable-catch-all`
  - `POST /v1/email/domains/{id}/enable-catch-all`
  - `POST /v1/email/domains/{id}/enable-receiving`
  - `POST /v1/email/domains/{id}/rotate-dkim`
  - `POST /v1/email/domains/{id}/verify`
  - `POST /v1/email/domains/{id}/warming`
  - `POST /v1/email/domains/{id}/warming/complete`
  - `POST /v1/email/domains/{id}/warming/pause`
  - `POST /v1/email/domains/{id}/warming/resume`
  - `POST /v1/email/onboarding-review/reapply`
  - `POST /v1/email/onboarding-review/respond`
  - `POST /v1/events`
  - `POST /v1/events/batch`
  - `POST /v1/extension-installations`
  - `POST /v1/extension-installations/{id}/disable`
  - `POST /v1/extension-installations/{id}/enable`
  - `POST /v1/extension-installations/{id}/upgrade`
  - `POST /v1/extensions`
  - `POST /v1/feedback`
  - `POST /v1/journeys`
  - `POST /v1/journeys/{id}/archive`
  - `POST /v1/journeys/{id}/pause`
  - `POST /v1/journeys/{id}/publish`
  - `POST /v1/journeys/{id}/resume`
  - `POST /v1/mailboxes`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/approve`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/cancel`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/deny`
  - `POST /v1/mailboxes/{id}/actions/{actionId}/retry`
  - `POST /v1/mailboxes/{id}/drafts`
  - `POST /v1/mailboxes/{id}/drafts/{draftId}/send`
  - `POST /v1/mailboxes/{id}/endpoints`
  - `POST /v1/mailboxes/{id}/grants`
  - `POST /v1/mailboxes/{id}/labels`
  - `POST /v1/mailboxes/{id}/messages`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/attachments/{attachmentId}/copy`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/discard`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/forward`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/release`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/reply`
  - `POST /v1/mailboxes/{id}/messages/{messageId}/reply-all`
  - `POST /v1/mailboxes/{id}/pause`
  - `POST /v1/mailboxes/{id}/policies`
  - `POST /v1/mailboxes/{id}/resume`
  - `POST /v1/mailboxes/{id}/threads/{threadId}/labels`
  - `POST /v1/mailboxes/{id}/threads/{threadId}/notes`
  - `POST /v1/media/{id}/complete`
  - `POST /v1/messages/scheduled/{id}/resume`
  - `POST /v1/messages/validate/email`
  - `POST /v1/namespaces`
  - `POST /v1/operations/{id}/retry`
  - `POST /v1/subscriptions`
  - `POST /v1/templates/families/{id}/members/{templateId}`
  - `POST /v1/templates/projects/{id}/entries`
  - `POST /v1/templates/{id}/publications`
  - `POST /v1/templates/{id}/publications/{publicationId}/render`
  - `POST /v1/templates/{id}/repository/credentials`
  - `POST /v1/templates/{id}/workspace`
  - `POST /v1/templates/{id}/workspace/check`
  - `POST /v1/templates/{id}/workspace/conflicts`
  - `POST /v1/templates/{id}/workspace/diff`
  - `POST /v1/templates/{id}/workspace/fixtures`
  - `POST /v1/templates/{id}/workspace/resources`
  - `POST /v1/templates/{id}/workspace/resources/{resourceId}/remove`
  - `POST /v1/templates/{id}/workspace/restore`
  - `POST /v1/templates/{id}/workspace/save`
  - `POST /v1/unsubscribe-groups`
  - `POST /v1/unsubscribe-groups/{id}/default`
  - `POST /v1/unsubscribe-groups/{id}/members`
  - `POST /v1/webhooks/{id}/deliveries/{deliveryId}/redeliver`
  - `POST /v1/webhooks/{id}/rotate-secret`
  - `PUT /v1/journeys/{id}/draft`
  - `PUT /v1/templates/{id}/workspace/assets`
- Changed schemas:
  - `ActorId`
  - `ActorTracking`
  - `ApiKey`
  - `ApiKeyPermissions`
  - `ApiKeyWithSecret`
  - `BillingProviderError`
  - `CampaignContent`
  - `CampaignContentInput`
  - `CampaignLatestRun`
  - `CampaignRun`
  - `ConflictError`
  - `Contact`
  - `ContactAccessConfig`
  - `ContactActivitySummary`
  - `ContactIdentity`
  - `ContactListItem`
  - `ContactPreferences`
  - `Conversation`
  - `ConversationDetail`
  - `ConversationMetadata`
  - `ConversationMetrics`
  - `ConversationParticipant`
  - `CreateTemplatePayload`
  - `CreateWebhookPayload`
  - `CustomTrackingStatus`
  - `DeliverabilityFacts`
  - `Design`
  - `DesignSettings`
  - `DispatchSendMessagePayload`
  - `DomainName`
  - `EmailAttachment`
  - `EmailCampaignContent`
  - `EmailCampaignContentInput`
  - `EmailChannelError`
  - `EmailContent`
  - `EmailDispatchContent`
  - `EmailDispatchSendMessagePayload`
  - `EmailDomainDetailed`
  - `EmailDomainVerification`
  - `ExternalServiceError`
  - `FlagDisabledError`
  - `ForbiddenError`
  - `HumanProfile`
  - `InternalError`
  - `MailboxExtensionId`
  - `Message`
  - `MessageContact`
  - `Operation`
  - `Organization`
  - `PaginationMeta`
  - `PaymentRequiredError`
  - `RateLimitedError`
  - `ResourceNotFoundError`
  - `SendMessagePayload`
  - `Template`
  - `TemplateCompliance`
  - `TemplateFamily`
  - `TemplatePerformance`
  - `TemplateSourceVersionId`
  - `TemplateSummary`
  - `TemplateVariable`
  - `ThemeColors`
  - `UnauthorizedError`
  - `UpdateTemplatePayload`
  - `UpdateWebhookPayload`
  - `ValidationError`
  - `WebhookEndpoint`
  - `WebhookEnqueueError`


## 2026-08-31.1

- Initial canonical OpenAPI 3.1 artifact for the Samva email API.
- Includes 172 operations, 129 paths, 147 schemas, and Samva metadata for scopes, retryability,
  idempotency, sensitive values, error categories, and branded identifiers.

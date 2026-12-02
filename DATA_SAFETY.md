# Google Play Data Safety — WorkPay

This draft describes the reviewed canonical v23 behavior and the billing implementation
which remains disabled.

## Current v23

| Area | Answer |
|---|---|
| Account required | No |
| Analytics | No verified analytics SDK |
| Advertising | No verified advertising SDK |
| App work-record collection | Data is stored locally only |
| Shifts, profiles, salaries and payments | Stored on device; not sent to a WorkPay server |
| Backups | User-directed encrypted export/import |
| Sharing | Only when the user explicitly exports or shares |
| Deletion | User deletes records or uninstalls app |
| Location | Not used |
| Contacts | Not used |
| Photos/media | Not collected; SAF destination access only |
| Device identifiers | No app analytics identifier collected |

## Future commercial implementation

Google Play processes purchase and payment data. If enabled, the server-side verifier receives
the Google purchase token and network/rate-limit metadata for validation and abuse prevention.
The app stores a purchase-token SHA-256 reference and expiry metadata, not the raw token.

The Play Console declaration must be confirmed against the final deployed worker and SDK
version. Before enabling billing, separately declare:

- purchase verification data
- transient purchase-token processing
- network/rate-limit metadata
- server retention period
- sharing with Google and the selected hosting provider
- deletion and privacy-contact channel

No Play Data Safety answer should claim server-side collection or retention until the worker
is deployed and its actual configuration is reviewed.

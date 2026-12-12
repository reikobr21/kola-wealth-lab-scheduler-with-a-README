# Kola's Wealth Lab scheduler

This public repository contains only a small GitHub Actions scheduler. The personal classroom, educational progress, Twelve Data key, provider prices, and historical bars remain in the private Wealth Lab.

## Cost and triggers

Uses the standard `ubuntu-latest` public-repository runner, no third-party actions, no dependency installation, no artifacts or caches, no paid services. The quarter-hour UTC schedule covers US regular-session hours across DST; the backend gates holidays and early closes. GitHub schedules can be delayed and are not a precise 15-minute SLA.

## Status: installed, not activated or verified

Automatic jobs require repository variable `WEALTH_LAB_REFRESH_ENABLED=true`. Leave unset until a successful manual verification. No Twelve Data API key belongs in GitHub.

1. Store the existing private Site service-access credential as encrypted Actions secret `WEALTH_LAB_SITE_ACCESS` through an authenticated secret-settings UI/API. Never put the value in chat, commits, README, issues, workflow inputs, or logs. This credential is not the Twelve Data API key.
2. Run the workflow manually from Actions and verify VTI quote/history freshness and backend readback. Public logs contain verification flags and counts, not provider prices/bars.
3. After success, set Actions repository variable `WEALTH_LAB_REFRESH_ENABLED` to `true`.
4. Inspect subsequent runs and the private dashboard timestamps. Disable automatic jobs by removing the variable or setting it to `false`.

The connected repository tools can edit files but cannot write encrypted Actions secrets or dispatch a workflow. Those steps remain incomplete until authenticated UI/API access is available. Do not claim activation from the presence of this YAML file.

## Visibility

Public is suitable for this credential-free scheduler and keeps standard hosted runner compute free. It does not make the classroom public. To switch this repository to private: Settings > General > Danger Zone > Change repository visibility > Make private. Private runner use draws from included compute and may be billable beyond that allowance; check budgets before enabling.

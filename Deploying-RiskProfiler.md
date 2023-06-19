## Overview

```mermaid
flowchart TD
    A[Start] --> AskH7[Ask H7 to provide latest code and database]
    AskH7 --> GH-pe-h7rp[Check phil-evans/h7-riskprofiler]
    AskH7 --> GetDB[Get WP database export from H7]

    GH-pe-h7rp --> GH-h7rp[Check OpenDRR/h7-riskprofiler]

    subgraph Synchronize OpenDRR/h7-riskprofiler
        GH-h7rp --> GH-h7rp-in-sync{In sync?}
    
        GH-h7rp-in-sync -- No --> GH-sync-h7rp["Run “Sync with H7” workflow<br/>(GitHub Actions) manually"]
    
        GH-sync-h7rp --> GH-sync-h7rp-succeed{Succeed?}
        GH-sync-h7rp-succeed -- No --> GH-h7rp-conflict[Check GitHub Actions log,<br/>and resolve merge conflict]
    end

    subgraph Synchronize OpenDRR/riskprofiler
        GH-h7rp-in-sync -- Yes --> GH-rp[Check OpenDRR/riskprofiler]
        GH-sync-h7rp-succeed -- Yes --> GH-rp
        GH-h7rp-conflict --> GH-rp

        GH-rp --> GH-rp-in-sync{In sync?}
        GH-rp-in-sync -- No --> GH-sync-rp["Run “Sync with H7” workflow<br/>(GitHub Actions) manually"]
    
        GH-sync-rp --> GH-sync-rp-succeed{Succeed?}
        GH-sync-rp-succeed -- No --> GH-rp-conflict[Check GitHub Actions log,<br/>and resolve merge conflict]

    end

    GetDB --> SanitizeDB["“Sanitize”" database]
    subgraph Prepare database
        SanitizeDB --> SaveDB[Save as<br>db-backup/riskprofiler_db.sql<br>in local<br>OpenDRR/riskprofiler<br>repository]
        SaveDB --> CommitDB[Commit to Git]
        CommitDB --> PushDB[Push to GitHub]
    end

    GH-sync-rp-succeed -- Yes --> ExportStaticSite["Run “Export static site for RiskProfiler.ca”<br>workflow (GitHub Actions) manually"]
    GH-rp-in-sync -- Yes --> ExportStaticSite
    GH-rp-conflict --> ExportStaticSite
    PushDB --------> ExportStaticSite

    ExportStaticSite --> CheckGHPages["Check result on https://opendrr.github.io/riskprofiler/"]

    CheckGHPages --> Releasable{Ready for<br>release?}

    Releasable -- Yes --> CreateRelease[Create release on GitHub]
    Releasable -- No --> End
    CreateRelease --> DownloadAssets[Download release assets]
    DownloadAssets --> ExtractZIP[Extract ZIP or tarball]
    ExtractZIP --> DeployToAWS[Deploy to AWS]
    DeployToAWS --> End


    click GH-pe-h7rp "https://github.com/phil-evans/h7-riskprofiler" "Open phil-evans/h7-riskprofiler in a new tab" _blank
    click GH-h7rp "https://github.com/OpenDRR/h7-riskprofiler" "Open OpenDRR/h7-riskprofiler in a new tab" _blank

    click GH-sync-h7rp "https://github.com/OpenDRR/h7-riskprofiler/actions/workflows/sync.yml" _blank
    click GH-sync-rp "https://github.com/OpenDRR/riskprofiler/actions/workflows/sync.yml" _blank

    click ExportStaticSite "https://github.com/OpenDRR/riskprofiler/actions/workflows/export-static-site.yml" _blank
    click CheckGHPages "https://opendrr.github.io/riskprofiler/" _blank

    click CreateRelease "https://github.com/OpenDRR/riskprofiler/releases/new" _blank
```

## More details

See also [Procedure to update RiskProfiler website](https://github.com/OpenDRR/SOPs/wiki/Procedure-to-update-RiskProfiler-website) wiki page.

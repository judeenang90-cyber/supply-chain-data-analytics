# Supply Chain Data Analytics

This project implements a blockchain-based analytics platform designed specifically for supply chain data management and insights generation. Built with Clarity, the contract enables data providers to register their sources, deploy predictive models with accuracy tracking, generate comprehensive analytics reports, and create actionable recommendations for supply chain optimization.

The platform leverages Clarity's maps for efficient storage of data sources, predictive models, analytics reports, and recommendations. Each component includes timestamping using `stacks-block-height` to maintain an immutable audit trail of all operations.

Key capabilities include data source registration with provider tracking, model deployment with accuracy validation (0-100 scale), multi-source analytics report generation, and priority-based recommendation creation (1-5 priority levels). The contract implements proper access controls to ensure only authorized principals can deploy models and generate reports, while allowing data providers to manage their own source statuses.

Information for the workflow for the latest v3 parquet production!

The version of training and results used for the pre-approval with the latest v3 parquet files can be found here: https://cernbox.cern.ch/files/spaces/eos/user/n/nkasarag/HHbbgg/training_versions/v3_common/Version_20250524_MVAID_forPreApp

Some updates and features add from the previous version of code used for pre-approval:
- Update the variables names according to latest parquet files for training
- Add feature for giving equal importance to all kl HHbbgg samples during training
- Update the micromamba environment to install
- Get predictions in batches to not fill the memory
- Include predictions for various up-down systematics. They are saved in respective samples folder such as in here: [link](https://cernbox.cern.ch/files/spaces/eos/user/n/nkasarag/HHbbgg/training_versions/v3_common/Version_20250524_MVAID_forPreApp/individual_samples/preEE/GluGlutoHHto2B2G_kl_1p00_kt_1p00_c2_0p00)
- Add score shapes for various kl samples like in here: [link](https://cernbox.cern.ch/files/spaces/eos/user/n/nkasarag/HHbbgg/training_versions/v3_common/Version_20250524_MVAID_forPreApp/ggHH_score_dist_other_single_H.png)
- Update the categorisation script to run muiltple runs and choose the best
- Add mass sculpting plots like in here: [link](https://cernbox.cern.ch/files/spaces/eos/user/n/nkasarag/HHbbgg/training_versions/v3_common/Version_20250524_MVAID_forPreApp/optuna_categorization/mass_sculpting_plots)
- Data-MC plots for SRs as usual in here for example: [link](https://cernbox.cern.ch/files/spaces/eos/user/n/nkasarag/HHbbgg/training_versions/v3_common/Version_20250524_MVAID_forPreApp/optuna_categorization/cat1/Data_MC_plots/mass.png)
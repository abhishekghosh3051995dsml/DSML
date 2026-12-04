python ".\nora_decomposition_pipeline.py" --interactions "..\intent_labels_sample_for_understand_interactions 1.csv" --labels "..\clustered_user_messages_3_balanced.xlsx" --until 6
python -m pip install igraph --index-url https://pypi.org/simple --trusted-host pypi.org --trusted-host files.pythonhosted.org


######
python ".\nora_data_analysis_v1.py" --file "C:\Datascience\interactions.csv" --out ".\interactions_data_analysis"


##
python .\nora_task_decomposition_phase1_.py --file "C:\Datascience\interactions_clean.parquet"


##
python .\nora_task_decomposition_phase_02.py --file "C:\Datascience\interactions_clean.parquet" --out ".\task_decomposition_v5"


####

python .\nora_knowledge_graph_v2.py
start .\task_decomposition_v7\nora_knowledge_graph.html


######
python -c "import pandas as pd; d=pd.read_parquet(r'C:\Datascience\interactions_clean.parquet'); c=d[d['source']=='chat_history']; print(c.columns.tolist()); print(c.head(2).T.to_string()[:3000])"


#######

python .\nora_check_repeats.py --file "C:\Datascience\interactions_clean.parquet" --id 00a62ae2 --api qtm_provisioning_status_daily_query


######


######
#########

python ".\intent_l2_l4_pipeline_v7.py" --input "C:\Users\AGhosh56\OneDrive - T-Mobile USA\Downloads\data.csv"


########

python ".\intent_l2_l4_pipeline_v9.py" --input "C:\Users\AGhosh56\OneDrive - T-Mobile USA\Downloads\data.csv" --baseline-manifest "C:\Datascience\nora_intent_v8\run_manifest.json"


#######

Inventory identities, Function Apps, Key Vaults, secrets and resources.
Validate Key Vault least privilege and scan source/configuration for shared credentials.
Create user × Function App × resource × entry/exit access-control matrix.


#####
python -m pip install sentence-transformers fastembed --index-url https://pypi.org/simple --trusted-host pypi.org --trusted-host files.pythonhosted.org
python nora_embedding_model_selection.py --text-col <message column> --label-col <L1 column>


#######

python -m pip install sentence-transformers --index-url https://pypi.org/simple --trusted-host pypi.org --trusted-host files.pythonhosted.org

##
python -m pip install umap-learn --index-url https://pypi.org/simple --trusted-host pypi.org --trusted-host files.pythonhosted.org

####

python -c "import sentence_transformers, umap; print('ok', sentence_transformers.__version__, umap.__version__)"


#########—-====#####

python -m pip install gt-all-minilm-l6-v2 --index-url https://pypi.org/simple --trusted-host pypi.org --trusted-host files.pythonhosted.org


######instruct####
Services and applications that are running in the background in the Azure VM or on the Azure Form pre-operators. So to see whether the system, whether the interfaces or the application is running, it will also monitor the memory footprint and all that stuff. Can you look for this Azure control? Application has to be monitored


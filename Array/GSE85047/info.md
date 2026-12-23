# GSE85047
样本类型：283 primary neuroblastoma tumor
## Files
clinical_survival.xls   临床信息文件，包含8列，sample_id,   age_at_diagnosis_days, event_overall, event_progression_free, inss, mycn_amplification, overall_survival_time_days, profression_free_survival_time_days

GSE85047_series_matrix.txt  芯片probe表达矩阵

GPL5175-3188.txt    probe信息文件

## Analysis

#### 生存分析

根据基因提取对应的probe信息，生成中间文件gene_anno.txt

python gene_anno_extractor.py --genes  IL23R,HIAT1 #PVRL2,PFKFB3

预后分析，输出OS与PFS的生存曲线图

python survival_analysis_GSE85047.py --genefile gene_anno.txt --outdir my_results

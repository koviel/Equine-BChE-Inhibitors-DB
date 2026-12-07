# Equine Butyrylcholinesterase (BChE) Inhibitors Database
# База данных ингибиторов бутирилхолинэстеразы лошади (*Equus caballus*)

[English](#english) | [Русский](#русский)

---

## English

### Overview
This repository contains a curated, standardized, and deduplicated database of soluble equine serum butyrylcholinesterase (*Equus caballus*, ChEMBL ID: `CHEMBL5763`) inhibitors, along with the Python preprocessing pipeline used to generate it. The dataset is designed for QSAR modeling, virtual screening, and predictive machine learning applications.

### Dataset Summary
* **File:** `BChE_Equus_caballus_clean_DB.csv` (semicolon-separated `;`)
* **Total unique compounds:** 4,813 (curated from 7,132 raw ChEMBL records)
* **Activity metric:** Half-maximal inhibitory concentration ($\text{IC}_{50}$, nM) and $\text{pIC}_{50}$
* **$\text{IC}_{50}$ range:** 0.0210 nM – 3,300,000.0 nM (97.5% of compounds have $\text{IC}_{50} \le 100\ \mu\text{M}$)
* **Median $\text{IC}_{50}$:** 3,240.0 nM (IQR: 524.2 – 13,900.0 nM)

### Data Curation Pipeline
1. **Target & Assay Filtering:** Extracted records strictly associated with *Equus caballus* BChE (`CHEMBL5763`) and quantitative $\text{IC}_{50}$ endpoints.
2. **Standardization:** Retained exact measurements (`=`) in nanomolar (`nM`) units; removed missing (`NaN`), non-numeric, and censored (`>`, `>=`) values.
3. **Deduplication:** Grouped records by canonical `SMILES` strings and calculated median $\text{IC}_{50}$ values to eliminate inter-laboratory outliers, followed by $\text{pIC}_{50}$ calculation ($\text{pIC}_{50} = 9 - \log_{10}(\text{IC}_{50})$).

### Repository Structure
* `BChE_Equus_caballus_clean_DB.csv` — Final cleaned and deduplicated dataset.
* `preprocessing.ipynb` — Jupyter Notebook containing the Python (`pandas`, `numpy`) data curation script.

---

## Русский

### Описание проекта
В репозитории представлена очищенная и стандартизированная база данных ингибиторов растворимой бутирилхолинэстеразы сыворотки крови лошади (*Equus caballus*, идентификатор ChEMBL: `CHEMBL5763`), а также скрипт предобработки данных на языке Python. База предназначена для построения предиктивных QSAR-моделей и проведения виртуального скрининга.

### Основные характеристики датасета
* **Файл данных:** `BChE_Equus_caballus_clean_DB.csv` (разделитель — точка с запятой `;`)
* **Количество уникальных соединений:** 4 813 (отобрано из 7 132 первичных записей ChEMBL)
* **Показатель активности:** концентрация полумаксимального ингибирования ($\text{IC}_{50}$, нМ) и логарифмический показатель $\text{pIC}_{50}$
* **Полный диапазон $\text{IC}_{50}$:** от 0,0210 нМ до 3 300 000,0 нМ (97,5% выборки имеют $\text{IC}_{50} \le 100\ \text{мкМ}$)
* **Медианное значение $\text{IC}_{50}$:** 3 240,0 нМ (межквартильный размах Q1–Q3: 524,2 – 13 900,0 нМ)

### Этапы предобработки данных
1. **Фильтрация по мишени и типу активности:** из исходной выгрузки отобраны записи, относящиеся к целевому ферменту *Equus caballus* (`CHEMBL5763`) с количественными значениями $\text{IC}_{50}$.
2. **Стандартизация:** оставлены только точные экспериментальные измерения (соотношение `'='`) в единой размерности (`nM`); исключены пропуски и нечисловые оценки.
3. **Дедупликация:** выполнена группировка по уникальным каноническим структурам `SMILES` с расчетом медианного значения $\text{IC}_{50}$ и вычислением показателя $\text{pIC}_{50}$.

### Состав репозитория
* `BChE_Equus_caballus_clean_DB.csv` — итоговая верифицированная база данных.
* `preprocessing.ipynb` — Jupyter Notebook со скриптом очистки и агрегации данных.

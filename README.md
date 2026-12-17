# Chest X-Ray Disease Classification

COMS 4995 - Deep Learning for Computer Vision, Columbia University
Anar Mammadov (am7245)

## Project Overview

This project is about multi-label chest X-ray disease classification. Two models, with and without metadata are trained and compared to state of the art models. Cross-dataset evaluation is used with the models trained on CheXpert and tested on NIH ChestX-ray14. The project also includes demographic performance analysis and Grad-CAM visualisation.

### Interactive Demo

The demo does not require the full datasets or retraining the models. 

1. Clone the repository
2. Download `image_only_best.pt` and `multimodal_best.pt` from the [trained checkpoints folder](https://drive.google.com/drive/folders/1KOXZxe4_LThyTQ3FBcaTPNR69jstmyVp?usp=sharing) to checkpoints/.

   The required directory structure is:

   ```text
   COMS4995_Final_Lung-Disease-Classification/
   ├── checkpoints/
   │   ├── image_only_best.pt
   │   └── multimodal_best.pt
   ├── demo_examples/
   ├── results/
   │   └── predictions.npz
   └── notebooks/
       └── 05_interactive_demo.ipynb
   ```

3. Open `notebooks/05_interactive_demo.ipynb` and run all cells in order. 

4. Select an example image from [`demo_examples/`](demo_examples/) and enter the corresponding age and sex provided in [`metadata.csv`](demo_examples/metadata.csv).

## Repository structure

| File or directory | Description |
| --- | --- |
| `notebooks/00_data_transfer.ipynb` | Optional backup and restoration of the original Colab workspace |
| `notebooks/01_data_exploration.ipynb` | Dataset exploration, preprocessing, patient-level splits and class weights |
| `notebooks/02_model_training.ipynb` | Image-only and multimodal model training |
| `notebooks/03_model_evaluation.ipynb` | Internal and external evaluation, pretrained benchmarks and demographic analysis |
| `notebooks/04_explainability.ipynb` | Grad-CAM and localization evaluation |
| `notebooks/05_interactive_demo.ipynb` | Interactive Gradio interface |
| `results/` | Saved metrics, predictions, training histories and figures |
| `demo_examples/` | Example images and metadata |
| `model_checkpoints_link.txt` | Link to trained model weights |
| `Presentation.pptx` | Project presentation |
| `Presentation video link.txt` | Presentation video link |

## Reproducing the experiments

### 1. Environment

The notebooks were developed for Google Colab.

Clone the repository in Colab if you want a local copy of the notebooks and saved results:

```bash
!git clone https://github.com/anar868/COMS4995_Final_Lung-Disease-Classification.git /content/lung-disease-classification
```

### 2. Obtain the datasets

#### NIH ChestX-ray14


Run the following commands from the repository root:

```bash
mkdir -p data/nih
cd data/nih

ids=(
  vfk49d74nhbxq3nqjg0900w5nvkorp5c
  i28rlmbvmfjbl8p2n3ril0pptcmcu9d1
  f1t00wrtdk94satdfb9olcolqx20z2jp
  0aowwzs5lhjrceb3qp67ahp0rd1l1etg
  v5e3goj22zr6h8tzualxfsqlqaygfbsn
  asi7ikud9jwnkrnkj99jnpfkjdes7l6l
  jn1b4mw4n6lnh74ovmcjb8y48h8xj07n
  tvpxmn7qyrgl0w8wfh9kqfjskv6nmm1j
  upyy3ml7qdumlgk2rfcvlb9k6gvqq2pj
  l6nilvfa9cg3s28tqv1qc1olm3gnz54p
  hhq8fkdgvcari67vfhs7ppg2w6ni4jze
  ioqwiy20ihqwyr8pf4c24eazhh281pbu
)

for i in "${!ids[@]}"; do
    filename=$(printf "images_%03d.tar.gz" "$((i+1))")
    wget -c "https://nihcc.box.com/shared/static/${ids[$i]}.gz" \
        -O "$filename" || break
done
```

Download the metadata:

```bash
BASE="https://huggingface.co/datasets/alkzar90/NIH-Chest-X-ray-dataset/resolve/2156ecbb72336ed7c46ac2ed35f0be55e37baa73/data"

wget -c "$BASE/Data_Entry_2017_v2020.csv"
wget -c "$BASE/train_val_list.txt"
wget -c "$BASE/test_list.txt"
```

Extract the image archives:

```bash
for archive in images_*.tar.gz; do
    tar -xzf "$archive" || break
done
```

Verify the dataset:

```bash
find images -name "*.png" | wc -l
wc -l Data_Entry_2017_v2020.csv
```

The resulting directory structure should be:

```text
data/nih/
├── images/
├── Data_Entry_2017_v2020.csv
├── train_val_list.txt
└── test_list.txt
```


#### CheXpert v1.0 Small

- [Official CheXpert dataset page](https://stanfordmlgroup.github.io/competitions/chexpert/)
- [Dataset mirror used in our experiments](https://huggingface.co/okamiwaw/globalmodel/resolve/b24ce03feb689319f4a36a2804307b0531b0327a/CheXpert-v1.0-small.zip)

Run the following commands from the repository root:

```bash
mkdir -p data
cd data

wget -c "https://huggingface.co/okamiwaw/globalmodel/resolve/b24ce03feb689319f4a36a2804307b0531b0327a/CheXpert-v1.0-small.zip"

unzip -nq CheXpert-v1.0-small.zip
mv CheXpert-v1.0-small chexpert
```

The expected directory structure is:

```text
data/
└── CheXpert-v1.0-small/
    ├── train/
    ├── valid/
    ├── train.csv
    └── valid.csv
```

Notebook 00 is optional and only applies if you have already created the workspace backup used during development.

### 3. Run the notebooks

- Run `01_data_exploration.ipynb` to generate processed CSVs and class weights under `data/processed/`. 
- Run `02_model_training.ipynb` to train the models.
- Run `03_model_evaluation.ipynb` to evaluate the models.
- Run `04_explainability.ipynb` for Grad-CAMs.
- Run `05_interactive_demo.ipynb` for the demo.

Disclaimer: 
AI has been used in this README file to make it easier to follow.

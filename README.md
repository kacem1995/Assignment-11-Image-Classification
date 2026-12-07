# Assignment 11 · Image classification using Random Forest

**Kacem Djilali Beloufa | Willis College · BIA 230**

The project classifies five categories in the supplied course archive. It compares a tuned Random Forest with an RBF support vector machine using the same 246 training and 62 test images. A separate image demonstrates prediction. The notebook includes executed outputs, classification reports, confusion matrices, and a feature importance chart.

## Run in Google Colab

1. Open [Google Colab](https://colab.research.google.com/). Choose **File → Upload notebook** and select **Assignment_11.ipynb**. For a published repository, you can also select the GitHub tab and paste the repository URL.
2. Select **Runtime → Run all**. When the notebook asks for a file, select the original **images (1).zip** or **images.zip** from Assignment 11. Keep the archive zipped. It contains JPEGs under images/category/.
3. Read the model comparison and try the predict_image function with another local image path.

## Run locally

Install Jupyter, NumPy, Matplotlib, Pillow and scikit-learn in a Python environment. Place the course ZIP beside the notebook and start Jupyter from that folder. Alternatively, set IMAGE_ARCHIVE to the ZIP's absolute path. The original run used scikit-learn 1.8.0, NumPy 2.3.5, Pillow 13.0.0 and Matplotlib 3.10.8.

## Findings

| Model | Test accuracy | Macro precision | Macro recall | Macro F1 |
| --- | ---: | ---: | ---: | ---: |
| Random Forest | 0.694 | 0.697 | 0.667 | 0.668 |
| RBF SVM | 0.661 | 0.700 | 0.638 | 0.644 |

The Random Forest identified 16 of 17 sunflowers and 4 of 11 pizzas. Its advantage over the SVM amounts to two test images. See **Assignment_11_Report.pdf** for interpretation and the deployment proposal.

## Data

Use the archive attached to the Willis College assignment to reproduce the exact run. The five categories and naming convention correspond to [Caltech 101](https://doi.org/10.22002/D1.20086). The course archive is supplied separately.

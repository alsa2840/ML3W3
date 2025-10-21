project name: metastasis patchnet for histopathologic cancer detection (ml3 week 3)

this project is a simple and clear baseline for the kaggle task. the goal is to predict if a 96x96 color image patch from a slide has tumor or not. we train a small image model (resnet18 by default) and use it to create a kaggle submission file. everything is kept basic and direct so it is easy to run and to grade. the code is clean and short and does not use special fonts or headers.

step 1: create a python virtual environment and install packages.
command:
python -m venv .venv
on windows:
.venv\Scripts\activate
on linux or mac:
source .venv/bin/activate
then run:
pip install -r requirements.txt

step 2: place the kaggle data under a folder, for example:
/data/histopathologic-cancer-detection
put the folders train and test there and the file train_labels.csv

step 3: train the model.
command:
python -m src.train --data_root /data/histopathologic-cancer-detection --model resnet18 --epochs 10 --batch_size 128 --img_size 96 --pretrained
after training, the best weights are saved to weights/best.pt

step 4: make predictions for the kaggle submission.
command:
python -m src.predict --data_root /data/histopathologic-cancer-detection --weights weights/best.pt --model resnet18 --img_size 96 --out submission.csv
upload submission.csv to kaggle to get a score.

notes: the split is stratified 90/10. training uses basic image augmentation and binary loss. the main metrics are roc auc and accuracy. you can switch to resnet34 or efficientnet_b0 by changing the model flag. gpu is optional but helps. no special formatting is used here so the text stays plain and simple.

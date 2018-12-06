scp -r ubuntu@10.1.128.128:~/Documents/giang_code/Whale/Whale_Kaggle ~/Downloads/

python train.py --depth 152 --num_workers 4

python train.py --depth 152 --num_workers 4 --lr 1e-3 --train_from 2 --model_path 1205_0538 --frozen_until 7

Huong dan:
https://forum.machinelearningcoban.com/t/loi-giai-cho-bai-toan-landmark-identification-challenge/48
https://gitlab.com/ngxbac/ZL

https://forum.machinelearningcoban.com/t/chia-se-bai-toan-landmark-identification-tu-cuoc-thi-zalo-ai-challenge/726
https://github.com/tqtg/zalo-landmark

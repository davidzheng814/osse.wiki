To train the latest model:
`python predict_model.py --test-files 1000 --batch-size 1024 --max-samples 15 --lr-pred 5e-4 --offsets 1 --discount --earliest-rollout --save-epochs 2`

To run the latest model for prediction:
`python predict_model.py --test-files 1000 --batch-size 20 --max-samples 50 --offsets 1 --earliest-rollout --data-dir ../../../physics-engine/training/ --load-model --predict predict`
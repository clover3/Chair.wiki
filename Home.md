Welcome to the Chair wiki!


# NLI Estimator Training

* estimator_main_v2.py
* classification_model_fn.py


# NLI Explain New codes

* explain/runner/train_only_nli.py
  * `def train_nli()`
* explain/runner/eval_accuracy.py
  * `def eval_nli()`
* explain/train_ex.py
  * Core implementation of the explain training. 
    * `class ExplainTrainer`
    * `class ExplainTrainerM `

# Robust Adhoc Related
* tlm/training/runner/run_ranking_estimator.py : Entry point
* tlm/training/input_fn.py
* tlm/training/ranking_model_fn.py 

* 
* tlm/robust/eval.py : Given NN prediction, evaluate MAP score
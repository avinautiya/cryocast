# CryoCast

Glacier ablation forecasting research prototype by Avi Nautiyal, Frisco High School.

## Download and run

Download [CryoCast_demo_software.zip](CryoCast_demo_software.zip), then extract the `cryocast` folder. It contains source code, trained checkpoints, example inputs, tests, and documentation.

From that folder in a Python environment:

```sh
python -m pip install -r requirements.txt
PYTHONPATH=src:scripts python scripts/predict_v4.py --bank artifacts/v4_final_models --input examples/v4_prediction_input.json --output prediction.json
```

The example uses archived Swiss weather and past context. It is a retrospective mechanics demonstration, not a fresh out-of-sample 2022 performance claim. The CLI supports FIN1, PLM, and RHO3.

See README.md and docs/predict_v4.md inside the archive for assumptions, source attribution, licensing, evaluation outcomes, and AI-use provenance. Field experiments do not establish consistent neural superiority over strong degree-day controls. This is research software, not an operational glacier warning service.

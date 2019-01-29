These are some notes useful for a possible future transition to Google TTS v1 API.

1. As typical, setup a virtualenv so we don't break our main Python environment in case of mistake, and also to help ensure a repeatable setup. Here, I arbitrarily chose Python 3.6 with Miniconda Python:
   ```sh
   conda create -n gttsv1 python==3.6
   
   conda activate gttsv1
   ```
2. install prereqs
   ```sh
   pip install google-cloud-texttospeech
   ```
   this automatically installs several other light packages.
3. try an [example](https://github.com/GoogleCloudPlatform/python-docs-samples/blob/master/texttospeech/cloud-client/quickstart.py)

However, the issue is that one needs to have setup Google Cloud Platform with billing.
How would this scale for individual users, who currently would be required to enter a credit card
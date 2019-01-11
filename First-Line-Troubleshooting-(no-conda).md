Create new environment: 

`virtualenv -p python3 talos_trouble`

Activate the environment: 

`source talos_trouble/bin/activate`

Install TensorFlow (once inside env):

`pip install tensorflow` OR `pip install tensorflow-gpu`

Install daily development version of Talos: 

`pip install git+https://github.com/autonomio/talos`

Get inside a python console (no jupyter for now!):

`python`

Perform a test using the minimal example:

import talos as ta

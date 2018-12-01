The system test, also known as calibration test, were designed to test the algorithm that calculates the Internet quality against a known usage of the bandwidth. Ideally, both should be the same but the reality is that this is not always the case. Therefore, this test's purpose is to help identify the difference and fix any mistake.

In order to simulate the usage of the network, a torrent client downloads multiple files with a specific speed. Using this technique, we are able to 'set' a quality for the network and the tix-system should be tuned to match it.

The result of the test can be used with the jupyter notebook in https://github.com/TiX-measurements/tix-time-processor in order to analyze the results more precisely.

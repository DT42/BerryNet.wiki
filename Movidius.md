BerryNet supports Movidius neural compute stick. Here are the steps to enable the support:

1. Install dependencies and inference engine:

    ```
    $ bash utils/install-movidius.sh
    ```

1. Update BerryNet inference engine settings
    1. Edit `/usr/local/bin/berrynet-manager`
        1. Replace `detection_fast_server.service` by `classify_movidius_server.service`
    1. Edit `/usr/local/berrynet/config.js`
        1. Set `config.inferenceEngine` from `detector` to `classifier`
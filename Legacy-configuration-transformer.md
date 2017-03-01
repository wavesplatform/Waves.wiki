It is possible to use built-in legacy configuration file transformer to transform old (pre v0.6.0) configuration file into the new one.

The transformer shipped with Waves Node starting from version 0.6.0.

## Using the transformer from the fat jar.

Download latest Waves jar from [GitHub releases page](https://github.com/wavesplatform/Waves/releases). For example, you've downloaded `waves-0.6.0.jar`.

Call the transformer by firing up:

    java -cp waves-0.6.0.jar com.wavesplatform.settings.LegacyConfigTransformer [old-config].json > [new-config].conf

## Using Waves DEB installed

Download and install the DEB package. 

Execute the following command:

    sudo java -cp "/usr/share/[waves|waves-testnet]/lib/*" com.wavesplatform.settings.LegacyConfigTransformer [old-config].json > [new-config].conf

To see the new configuration without wrting it to disk just ommit redirection to new file from the commands above.
Some recent changes in _Slack API_ remove the `bot` scope from RTM API. Thas basically means the for all new applications it's not possible to use the _RTM API_ and the old ones will stop working at the end of 2020.

The _0.19.4_ will use the _Event API_ which has the drawback of being not compatible with the _Express_ stack of **Node-RED**, for this reason the webhook server is running in a separate Express app on a different port (that can be configured in the connecttion panel).

Follow the updated instruction [[here|Slack-Receiver-node]] to upgrade to the new connection params.
# Erlang-Red Flow Testsuite

A collection of unit-tests in flow form to ensure node compatibility between Node-RED and Erlang-Red. They provide a definition of what functionality is expected from the existing core nodes of Node-RED.

These flows are designed to be executed using the orignal [Node-RED](https://nodered.org) and the Erlang version - [Erlang-Red](https://github.com/gorenje/erlang-red).

## Using these tests

These flows utilise the [erlang-red-unittest](https://github.com/gorenje/erlang-red-unittesting-nodes) nodes to ensure conformance and are also packaged with the unittest package as example flows.

If you install the [unittest package](https://flows.nodered.org/node/@gregoriusrippenstein/erlang-red-unittest), then all tests will be available via the import dialog, under examples:

![img](.images/import-export-dialog.png)

Tests can also be loaded via the testing sidebar by clicking on the refresh button:

![img](.images/testing-sidebar.png)

## How do these flows work?

Each flow has one or more active inject node. At the beginning of a test, all active inject nodes are triggered by the [unit test engine](https://github.com/gorenje/erlang-red/blob/c0cdebe6e0af83747fe406771bd50cf6ad59a528/src/servers/ered_unittest_engine.erl#L193-L200) - that starts a flow running.

The [assert nodes](https://flows.nodered.org/node/@gregoriusrippenstein/erlang-red-unittest) can be used to ensure specific parts of the flow are reached or not reached and that specific values are set on the message object at specific points of the flow. These nodes then provide the answer to the question: did the flow succeed or not? Was the tested functionality correct?

These tests are also triggered when eunit is called by rebar. Each flow becomes a [single test case](https://github.com/gorenje/erlang-red/blob/c0cdebe6e0af83747fe406771bd50cf6ad59a528/test/flow_file_test.erl#L199-L217) and are executed in parallel. The test case has a timeout of three seconds and if a flow isn't completed in those three seconds, it is marked as having failed.

This timeout can be extended by setting the `ERED_TIMEOUT` value in the environement tab of the flow test:

![img](.images/flow-test-settings.png)

If a test is failing because the corresponding functionality does not exist, then the `ERED_PENDING` flag should be set to true. This makes a test todo - something needs to be implemented to make the test work. This should not be used to ignore incorrect behaviour or bugs.

It also possible to exclude test flows from being executed by eunit by setting the `ERED_NOT_EUNIT` flag to **true** (I am not undefinitely a fan of double negations). Why a flow test should not be run by eunit is related to the fact that Cowboy isn't started when doing eunit testing, so the http nodes, for example, don't work.

## Guarantees of correctness?

None.

I definitely make [an effort](https://discourse.nodered.org/t/switch-node-check-all-mode-and-otherwise-why-does-otherwise-not-match/96794) to get things right, but I also make mistakes.

## Can I add/correct a test case for a node?

Yes please!

See above for how, ideally via FlowHub because of the artifacts but I can also do that - so you can even just [mail](mailto:testflows@spread-the.love) me the test flow :)

## Viewing the test visually?

Any of these tests can be viewed online by replacing the corresponding flow id in the url [https://tests.erlang-red.org/f/33a7d04138555e29](https://tests.erlang-red.org/f/33a7d04138555e29).


## License

Oh, yes nearly forgot the most importart part: there is no license because I forgot to add one. Just don't do anything evil with this stuff. Or drop me a line and I'll [exclude you](https://opensource.stackexchange.com/questions/2468/is-there-a-license-which-prevents-misuse-of-the-source-code/2471#2471) from that sentiment.

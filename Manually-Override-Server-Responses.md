The Overrides panel on the right side of the Actions tab lets you manually tweak the server responses and investigate the fault tolerance of your app.

[[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_actions_override.png|alt=octocat]]

Drag an action from the list on the left side to the PENDING OVERRIDES section.

[[https://github.com/forcedotcom/lightning-inspector/blob/main/images/inspector_actions_override_pending.png|alt=octocat]]

The next time the same action is enqueued to be sent to the server, the framework won't send it. Instead, the framework mocks the response based on the override option that you choose. Here are the override options.

* Override the Result
* Error Response Next Time
* Drop the Action
* Note

**Note:** The same action means an action with the same name. The action parameters don't have to be identical.
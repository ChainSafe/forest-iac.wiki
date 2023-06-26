## Response Procedure for an Exposed New Relic Destination ID

This guide is designed to assist in the event that a New Relic Destination ID becomes exposed. It outlines step-by-step actions to take to mitigate potential risks and safeguard our systems.


### Initial Action: Delete Associated Workflows
The initial response to exposure involves the deletion of any workflows associated with the exposed Destination ID.

- Navigate to the `Alerts and AI` section on the New Relic Home Page.
- From there, select `Workflows`
- Find and select the associated `workflows` with the exposed `Destination ID`.
- Choose the option to delete these workflows.

Remember to confirm the deletion when prompted. It's important to be sure that you're deleting the correct workflows, as this action is irreversible.

### Secondary Action: Delete the Exposed Destination

After removing the associated workflows, the next step is to delete the compromised destination itself.

- Return to the `Alerts and AI` section on The New Relic Home Page.
- This time, navigate to Destination.
- You'll see two tabs: `Notification Logs` and `Destinations`. Choose the Destinations tab.
- From the list, select the exposed destination that needs to be deleted.
- Choose the delete option.

Again, verify that you're deleting the right destination, as this action cannot be undone.

### Final Action: Restoration of the Destination ID

Once the exposed destination and associated workflows have been successfully removed, the next step is to restore the Destination ID.

Follow the detailed instructions provided in the New Relic documentation. You can access this by clicking [here](https://docs.newrelic.com/docs/alerts-applied-intelligence/notifications/notification-integrations/#slack).

Remember, the restoration process should be done with care. Ensure that the new Destination ID is securely stored and shared to avoid future exposures.

## Conclusion
The exposure of a New Relic Destination ID is a significant event that requires immediate action. By following these steps, you can mitigate potential harm and promptly restore operations. As always, prioritize the security of your IDs to prevent such events in the future



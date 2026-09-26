# Search integrations

Any app can add its own results to the Axiris search: tracks from a player, notes, tasks, people from a birthday app, anything that has a name. No library and no permission are needed: you write one `ContentProvider`, declare it in the manifest, and the user switches your app on in **Settings > Search**.

The full contract, with the columns, a complete example and how to make sure only Axiris can read your data, is in the **[integrations guide](https://github.com/m-i-n-a-r/axiris/tree/master/integrations)**.

The first app with an integration is [Birday](https://github.com/m-i-n-a-r/birday): search a name in Axiris and you get the event, the days left and the picture. Built one yourself? Let me know and I'll list it!

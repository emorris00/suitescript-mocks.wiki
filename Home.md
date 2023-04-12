Welcome to the suitescript-mocks wiki!

You can choose whether to output logs to the console by setting outputDebugLogs, outputErrorLogs, and outputAuditLogs on SuiteScriptMocks.

Records can be added by creating them with new record.Record and then adding them to SuiteScriptMocks.records
Saved records will populate SuiteScriptMocks.savedRecords
Created records will populate SuiteScriptMocks.createdRecords

Searches can be added by creating them with new search.Search and then adding them to SuiteScriptMocks.searches
To mock dynamically created and run searches you can add search results to SuiteScriptMocks.searchResults. Every time a search is created using search.create it will consume the first results array in that property.

Caches can be set using SuiteScriptMocks.caches

Sent emails are added to SuiteScriptMocks.sentEmails

Tasks can be added by creating them and then adding them to SuiteScriptMocks.tasks

The currentScript, currentUser, and currentSession retrievable by N/runtime can be set on SuiteScriptMocks.

Use SuiteScriptMocks.reset to reset the state of the mocks library. Advisable to do before every test run, likely in a beforeEach.

For specific examples please look at the tests in the repo.
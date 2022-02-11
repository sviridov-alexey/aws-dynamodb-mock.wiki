1. New API Methods support
- UpdateItem
- BatchGetItem
- ListTables
- TransactGetItems
- TransactWriteItems
- --UpdateTable--
- --UpdateTimeToLive--

2. Testability improvements
- Log executed queries
- Record request for assertions
- Add throttling probability

3. Compatibility improvements
- Support global indexes
- Run tests against both targets our and aws dynamo mock
- Server mode (to reuse existing code)
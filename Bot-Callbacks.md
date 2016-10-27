These can be used in the extended BotBase class

e.g.
```
class MyClass extends BotBase {
    
    onSessionReady(sessionID, cookies, apiKey)
    {
        super.onSessionReady(sessionID, cookies, apiKey);
        
        ... your code here
    }
}
```

### onSessionReady(sessionID, cookies, apiKey);

### onLogOnFail(logonResp)

### onLogOn(logonResp)

### onLoadInventory(invErr, items)

### self.onStockShop(skins)
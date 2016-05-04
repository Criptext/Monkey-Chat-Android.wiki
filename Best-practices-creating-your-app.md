This Wiki is created to give developers all the best practices creating an app with MonkeySDK and MonkeyUIKit

## Action Bar

It is important to give the user feedback about the status connection. We suggest to create a function that change the action bar title depending on your connection status:

```
public void setActionBarTitle(int state){
        if(getSupportActionBar()==null)
            return;
        if(state==1){//Connecting
            getSupportActionBar().setTitle("Connecting...");
        }else if(state==2){//Connected
            getSupportActionBar().setTitle(getResources().getString(R.string.chat_name));
        }else if(state==3){//Without internet
            getSupportActionBar().setTitle("Waiting for network...");
        }
}
```

We suggest to use this function in the OnResume method, in the onSocketDisconnected method and in the onMessageBatchReady method.
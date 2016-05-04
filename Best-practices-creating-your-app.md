This Wiki is created to give developers all the best practices at the moment of create an app with MonkeySDK and MonkeyUIKit

## Connecting with MonkeySDK

When you connect to monkeySDK you have to be sure that it is actually connected. Because of connectivity problems monkeySDK could be disconnected. To validate these scenarios we suggest to put this lines inside the onResume method:

```java
@Override
protected void onResume() {
    super.onResume();
    if(MonkeyKit.instance()!=null && MonkeyKit.instance().isInialized() && !MonkeyKit.instance().monkeyIsConnected()) {
        MonkeyKit.instance().onResume();
    }
}
```

## Action Bar

It is important give the user feedback about the status connection. We suggest create a function that change the action bar title depending on your connection status:

```java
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

We suggest to use this function in the OnResume method, in the onSocketDisconnected method and in the onMessageBatchReady method:

```java
@Override
protected void onResume() {
    super.onResume();
    if(MonkeyKit.instance()!=null && MonkeyKit.instance().isInialized() && !MonkeyKit.instance().monkeyIsConnected()) {
        setActionBarTitle(1);
    }
    else{
        setActionBarTitle(2);
    }
}

@Override
public void onSocketDisconnected() {
    setActionBarTitle(1);
}

@Override
public void onMessageBatchReady(ArrayList<MOKMessage> messages) {
    setActionBarTitle(2);
}
```

## Requesting pending messages

MonkeySDK use a background service that receives the incoming messages but to be sure that you are synced with all your new messages we suggest to include this lines inside the OnResume method:

```java
@Override
protected void onResume() {
    super.onResume();
    if(MonkeyKit.instance()!=null)
        MonkeyKit.instance().sendSync(MonkeyKit.instance().getLastTimeSynced());
}
```

It is important also to update the last time synced, we suggest to do it inside the onMessageRecieved, onMessageBatchReady, onDeleteRecieved and onNotificationReceived method. For example:

```java
@Override
public void onDeleteRecieved(MOKMessage message) {
    if(message.getMessage_id()!=null && message.getMessage_id().length()>0 && !message.getMessage_id().equals("0")){
        MonkeyKit.instance().setLastTimeSynced(Long.parseLong(message.getDatetime()));
    }
}
```

 

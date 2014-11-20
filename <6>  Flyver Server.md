### **Flyver Server**

Flyver server is a module, that allows connectivity between the SmartDrone and some different application.
It is implemented as a constantly running background service and is not intended for any different use, hence it should be instantiated only once, via intent.

It provides JSON based communication which allows to control the drone and the attached devices.
Every JSON must have a field named "key" with the respective value for the command associated with it.
Example JSON: **{"action":"increase","key":"throttle","value":1.0}**, which is used to send a command to increase the throttle by 1(in this context 1 means 1%).

So how can you use it in your application.

First you need to establish a ServiceConnection

        final Intent intent = new Intent(getApplicationContext(), Server.class);
        ServiceConnection connection = new ServiceConnection() {
            @Override
            public void onServiceConnected(ComponentName name, IBinder service) {
                Server.LocalBinder localBinder = (Server.LocalBinder) service;
                startService(intent);
            }

            @Override
            public void onServiceDisconnected(ComponentName name) {
                //Custom code here
            }
        };

The LocalBinder interface may be used to request a server instance, so that you can modify it on demand via dependency injection.

After the service is started, a client application could connect to it via raw Socket

            Socket connection = new Socket(MainControl.getServerIP(), 51342);

and then open the input/output streams

            BufferedReader input = new BufferedReader(new InputStreamReader(connection.getInputStream()));
            PrintWriter output = new PrintWriter(connection.getOutputStream(), true);

Now the server and client applications are open for communication.


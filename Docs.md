# Documentation

Doxygen documentation can be found here: [Docs](https://bartekprtc.github.io/rito/)

# Use cases

This chapter presents example use cases for each utility class.

## Lcu_process_handler

### Getting LCU process parameters

Pretty much the only use case for this class. App-port and remoting-auth-token are required to establish either REST or Websocket connection to LCU.

``` cpp
#include <iostream>

#include <rito/lcu_process_handler.h>
#include <rito/exception.h>

int main()
{
    rito::Lcu_process_handler process_handler;
    try {
        auto params = process_handler.get_lcu_process_parameters();
        std::cout << "Auth token: " << params.remoting_auth_token 
                  << ", port: " << params.app_port << std::endl;
    }
    catch (const rito::Exception& e) {
        std::cout << e.what() << std::endl;
    }
}
```

You may catch more specific exceptions (refer to Doxygen docs).

## Riot_rest_handler

This class wraps REST communication with Riot APIs. You can get list of available APIS at [Riot developer site](https://developer.riotgames.com/apis) (you have to be logged in).

### GET request

This example shows how to get summoner IDs by summoner name.

```cpp
#include <iostream>

#include <rito/riot_rest_handler.h>
#include <rito/exception.h>

int main()
{
    rito::Riot_rest_handler rest_handler("<YOUR_API_KEY>");
    try {
        rest_handler.set_region(rito::Region::eune); // You have to set region
        auto response = rest_handler.request(rito::Request_type::http_get, "/lol/summoner/v4/summoners/by-name/<YOUR_SUMMONER_NAME>");
        if (response.status == 200) { // OK
            std::cout << "Response: " << response.response << std::endl;
        } else {
            std::cout << "Status code: " << response.status
                      << ", error reason: " << response.reason
                      << ", response: " << response.response << std::endl;
        }
    } catch (const rito::Exception& e) {
        std::cout << e.what() << std::endl;
    }
}

```

You may catch more specific exceptions (refer to Doxygen docs).

## Lcu_rest_handler

This class wraps REST communication with League client. There are many endpoints to connect to and there are some unofficial sources which list most/all of them. 
- [https://lcu.vivide.re/](https://lcu.vivide.re/) shows endpoints online
- [LCU explorer](https://github.com/HextechDocs/lcu-explorer), which I recommend

### GET request

This example shows how to get data of current summoner (summoner which is currently logged in).

```cpp
#include <iostream>

#include <rito/lcu_rest_handler.h>
#include <rito/exception.h>

int main()
{
    rito::Lcu_rest_handler rest_handler;
    try {
        auto response = rest_handler.request(rito::Request_type::http_get, "/lol-summoner/v1/current-summoner");
        if (response.status == 200) { // OK
            std::cout << "Response: " << response.response << std::endl;
        } else {
            std::cout << "Status code: " << response.status
                      << ", error reason: " << response.reason
                      << ", response: " << response.response << std::endl;
        }
    } catch (const rito::Exception& e) {
        std::cout << e.what() << std::endl;
    }
}
```

You may catch more specific exceptions (refer to Doxygen docs).

## Lcu_websocket_handler

This class helps with websocket connection to LCU. It allows for sending and receiving messages. 

### Message loop

This is a simple example on how to send and receive messages in a loop. Also it shows how to make use of multiple threads:

```cpp
#include <iostream>
#include <thread>

#include <rito/lcu_websocket_handler.h>

class Lcu_connection {
public:
    Lcu_connection() {
        // Register callbacks
        ws_handler.register_on_connected_callback([this](){on_connected();});
        ws_handler.register_on_disconnected_callback([this](){on_disconnected();});
        ws_handler.register_message_callback([this](const auto& msg){on_message(msg);});

        // Start event loop thread
        auto event_loop_thread = std::thread(&rito::Lcu_websocket_handler::run, &ws_handler);

        // Send messages
        for(;;) {
            std::string input;
            std::getline(std::cin, input);
            if (input == "quit") break;

            if (is_connected)
                ws_handler.send_message(input);
            else
                std::cout << "LCU is not connected!" << std::endl;
        }

        // Stop event loop thread
        ws_handler.stop();
        event_loop_thread.join();
    }
    void on_connected() {
        is_connected = true;
    }
    void on_disconnected() {
        is_connected = false;
    }
    void on_message(const std::string& msg) {
        std::cout << "Message: " << msg << std::endl;
    }

private:
    bool is_connected{false};
    rito::Lcu_websocket_handler ws_handler;
};

int main()
{
    Lcu_connection conn;
}

```

Even though LCU implements WAMP protocol, you can send simple messages, such as `Help` or `OnJsonApiEvent`. More examples can be found here: [https://www.mingweisamuel.com/lcu-schema/tool/#/](https://www.mingweisamuel.com/lcu-schema/tool/#/). You can send WAMP messages (such as `["5", "OnJsonApiEvent"]`), but it's easier to use Lcu_wamp_handler class for that.

## Lcu_wamp_handler

This class extends Lcu_websocket_handler functionality and simplifies calls to LCU API.

### Registering for all LCU events

This example shows how to embed Lcu_wamp_handler into your application and how to make use of multiple threads. It shows registration process (in this case, for all events). List of possible events can be obtained by running call() on Lcu_wamp_handler or `Help` request on either Lcu_rest_handler or Lcu_websocket_handler.

```cpp
#include <iostream>
#include <thread>

#include <rito/lcu_wamp_handler.h>

class Lcu_connection {
public:
    Lcu_connection() {
        // Register callbacks
        wamp_handler.register_on_connected_callback([this](){on_connected();});
        wamp_handler.register_on_disconnected_callback([this](){on_disconnected();});
        wamp_handler.register_event_callback([this](const auto& event, const auto& details) {
            on_event(event, details);
        });
        wamp_handler.register_call_result_callback([this](const auto& id, const auto& result) {
            on_call_result(id, result);
        });
        wamp_handler.register_call_error_callback([this](const auto& id, const auto& err_type, const auto& err_desc) {
            on_call_error(id, err_type, err_desc);
        });

        // Start event loop thread
        auto event_loop_thread = std::thread(&rito::Lcu_wamp_handler::run, &wamp_handler);

        // UI loop
        for(;;) {
            std::string input;
            std::getline(std::cin, input);
            if (input == "quit") break;

            if (is_connected) {
                if (input == "subscribe") {
                    wamp_handler.subscribe("OnJsonApiEvent"); // Subscribes for all events. From now on, onEvent should
                                                              // be triggered every time event is received
                } else if (input == "unsubscribe") {
                    wamp_handler.unsubscribe("OnJsonApiEvent"); // Unsubscribes from all events
                }
            } else {
                std::cout << "LCU is not connected" << std::endl;
            }
        }

        // Stop thread
        wamp_handler.stop();
        event_loop_thread.join();
    }
    void on_connected() {
        is_connected = true;
        std::cout << "LCU connected" << std::endl;
    }
    void on_disconnected() {
        is_connected = false;
        std::cout << "LCU disconnected" << std::endl;
    }
    void on_event(const std::string& event, const std::string& event_body) {
        std::cout << "[EVENT] name: " << event << ", event body: " << event_body << std::endl;
    }

    void on_call_result(const std::string& id, const std::string& result) {
        std::cout << "[CALL RESULT] ID: " << id << ", result: " << result << std::endl;
    }

    void on_call_error(const std::string& id, const std::string& error_type, const std::string& error_description) {
        std::cout << "[CALL ERROR] ID: " << id
                  << ", error type: " << error_type
                  << ", error description: " << error_description << std::endl;
    }

private:
    bool is_connected{false};
    rito::Lcu_wamp_handler wamp_handler;
};

int main()
{
    Lcu_connection conn;
}

```

### Calling LCU functions

This example shows how to call LCU functions. One call() call will result one response: either onCallResult or onCallError, depending on LCU response. 

LCU functions can be found on [https://www.mingweisamuel.com/lcu-schema/tool/#/](https://www.mingweisamuel.com/lcu-schema/tool/#/). They can be called with or without arguments. Examples:
- **lol-champions** plugin offers **GetLolChampionsV1OwnedChampionsMinimal** function, which doesn't require any arguments. Call to that function would look like this: `call("someid", "GetLolChampionsV1OwnedChampionsMinimal");`
- **builtin** command **Help** offers two optional arguments: *target* and *format*. It can be called like this: `call("someid", "Help", "RemotingHelpFormat", "Console");`. Also, this is how you can get help on specific command - by calling `Help` with first argument being name of function you want help on, for example: `call("someid", "Help", "GetLolShutdownV1Notification");`

```cpp
#include <iostream>
#include <thread>

#include <rito/lcu_wamp_handler.h>

class Lcu_connection {
public:
    Lcu_connection() {
        // Register callbacks
        wamp_handler.register_on_connected_callback([this](){on_connected();});
        wamp_handler.register_on_disconnected_callback([this](){on_disconnected();});
        wamp_handler.register_event_callback([this](const auto& event, const auto& details) {
            on_event(event, details);
        });
        wamp_handler.register_call_result_callback([this](const auto& id, const auto& result) {
            on_call_result(id, result);
        });
        wamp_handler.register_call_error_callback([this](const auto& id, const auto& err_type, const auto& err_desc) {
            on_call_error(id, err_type, err_desc);
        });

        // Start event loop thread
        auto event_loop_thread = std::thread(&rito::Lcu_wamp_handler::run, &wamp_handler);

        // UI loop
        for(;;) {
            std::string input;
            std::getline(std::cin, input);
            if (input == "quit") break;

            if (is_connected) {
                if (input == "call_correct") {
                    wamp_handler.call("some_id", "Help", "RemotingHelpFormat", "Console");
                } else if (input == "call_incorrect") {
                    wamp_handler.call("some_id", "Help", "RemotingHelpFormat", "Console", "aa"); // Too many args
                }
            } else {
                std::cout << "LCU is not connected" << std::endl;
            }
        }

        // Stop thread
        wamp_handler.stop();
        event_loop_thread.join();
    }
    void on_connected() {
        is_connected = true;
        std::cout << "LCU connected" << std::endl;
    }
    void on_disconnected() {
        is_connected = false;
        std::cout << "LCU disconnected" << std::endl;
    }
    void on_event(const std::string& event, const std::string& event_body) {
        std::cout << "[EVENT] name: " << event << ", event body: " << event_body << std::endl;
    }

    void on_call_result(const std::string& id, const std::string& result) {
        std::cout << "[CALL RESULT] ID: " << id << ", result: " << result << std::endl;
    }

    void on_call_error(const std::string& id, const std::string& error_type, const std::string& error_description) {
        std::cout << "[CALL ERROR] ID: " << id
                  << ", error type: " << error_type
                  << ", error description: " << error_description << std::endl;
    }

private:
    bool is_connected{false};
    rito::Lcu_wamp_handler wamp_handler;
};

int main()
{
    Lcu_connection conn;
}
```

### Event handler - persistent subscriptions

Every time we disconnect from LCU (e.g., due to client restart), subscription information gets lost. Each time connection is made, all subscriptions have to be made again. Simple event handler with persistent subscriptions could look like this:

```cpp
#include <iostream>
#include <thread>
#include <vector>

#include <rito/lcu_wamp_handler.h>

class Event_handler {
public:
    Event_handler() {
        // Register callbacks
        wamp_handler.register_on_connected_callback([this](){on_connected();});
        wamp_handler.register_on_disconnected_callback([this](){on_disconnected();});
        wamp_handler.register_event_callback([this](const auto& event, const auto& details) {
            on_event(event, details);
        });
        wamp_handler.register_call_result_callback([this](const auto& id, const auto& result) {
            on_call_result(id, result);
        });
        wamp_handler.register_call_error_callback([this](const auto& id, const auto& err_type, const auto& err_desc) {
            on_call_error(id, err_type, err_desc);
        });
    }

    void run() {
        // Start event loop thread
        auto event_loop_thread = std::thread(&rito::Lcu_wamp_handler::run, &wamp_handler);

        // UI loop
        for(;;) {
            std::string input;
            std::getline(std::cin, input);
            if (input == "quit") break;
        }

        // Stop thread
        wamp_handler.stop();
        event_loop_thread.join();
    }

    void add_event_subscription(const std::string& event_name) {
        events.push_back(event_name);
    }
    void on_connected() {
        is_connected = true;
        std::cout << "LCU connected" << std::endl;
        for (const auto& event : events) {
            std::cout << "Subscribing for " << event << " event" << std::endl;
            wamp_handler.subscribe(event);
        }
    }
    void on_disconnected() {
        is_connected = false;
        std::cout << "LCU disconnected" << std::endl;
    }
    void on_event(const std::string& event, const std::string& event_body) {
        std::cout << "[EVENT] name: " << event << ", event body: " << event_body << std::endl;
    }

    void on_call_result(const std::string& id, const std::string& result) {
        std::cout << "[CALL RESULT] ID: " << id << ", result: " << result << std::endl;
    }

    void on_call_error(const std::string& id, const std::string& error_type, const std::string& error_description) {
        std::cout << "[CALL ERROR] ID: " << id
                  << ", error type: " << error_type
                  << ", error description: " << error_description << std::endl;
    }

private:
    bool is_connected{false};
    rito::Lcu_wamp_handler wamp_handler;
    std::vector<std::string> events;
};

int main()
{
    Event_handler eh;
    eh.add_event_subscription("OnJsonApiEvent_lol-chat_v1_conversations");
    eh.add_event_subscription("OnJsonApiEvent_lol-chat_v1_friend-groups");
    eh.run();
}
```
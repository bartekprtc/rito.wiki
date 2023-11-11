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

### GET Request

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

## Lcu_websocket_handler

## Lcu_wamp_handler
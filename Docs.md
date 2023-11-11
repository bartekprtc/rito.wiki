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
        std::cout << "Auth token: " << params.remoting_auth_token << ", port: " << params.app_port << std::endl;
    }
    catch (const rito::Exception& e) {
        std::cout << e.what() << std::endl;
    }
}
```

You may catch more specific exceptions (refer to Doxygen docs).

## Riot_rest_handler

## Lcu_rest_handler

## Lcu_websocket_handler

## Lcu_wamp_handler
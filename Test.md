# Abstract
This is the integration test guide that you can use to complete your own tests and generate reports.

# Getting started
- ### Running Statistics Server
    
        $ go run tools/statistics/statistics_server.go -listen [address:port] -refresh [interval(s)]
        
    **-listen**: statistics listen address, default 0.0.0.0:8080
        
    **-refresh**: statistics data refresh interval(s), server will only keep the last {refresh} data
        


- ### Running Multiple Peer
        $ go run tools/broadcast/main.go -peers [address:port] -server [address:port] -local_addr [address] 
    **-peers**: The peers to connect to
    
    **-listen**: Listen address (default: tcp://0.0.0.0:8888)
    
    **-server**: Statistics server address (default: localhost:8080)
        
    **-local_addr**: Local address to identify this peer
    
    **-path**: Address book file path (default: ./address_book.json)
    
    **-out**: Max num of outbound peer
    
    **-in**: Max num of inbound peer
    
    **-master**: Master peer(true: peer will send test message periodically; false: peer don't send any message)
    
- ### Check Test Result

    1. running broadcast_test_tools
            
            go run test/broadcast/broadcast_test_tools.go -server [address:port] -nodes [nodeCount]
   
       **-server**: statistics server address, default localhost:8080
       
       **-nodes**: Number of the peer
    
    2. check broadcast_test_tools return value
    
        **0(test pass)**:
            
            1. Any two peers are reachable
            2. All message is broadcasted to every peer
        
        **1(not pass)**:  you should check all statistics data to find the problem
                
            1. Exist two peers are unreachable
            2. Exist message that isn't broadcasted to every peer
            
# Tools Detail

## statistics_server

Aggregate peer's neighbor/message data, and provide the rest apis to access the data.

- ### usage
        $ go run tools/statistics/statistics_server.go -listen [address:port] -refresh [interval(s)]
    
    **-listen**: statistics listen address, default 0.0.0.0:8080
    
    **-refresh**: statistics data refresh interval(s), server will only keep the last {refresh} data
- ### rest api
    1. report neighbors to statistics server
                
            POST  /neighbor/{addr}
            
            Body:
            [
              {
                "Address":"192.168.1.2:8888",
                "OutBound": "true",
              }
            ]
    2. get current p2p net topo info
                    
            GET  /topos
            
            Result:
            {
              "192.168.1.2:8888":
                  [
                    {
                      "Address":"192.168.1.3:8888",
                      "OutBound": "true",
                    }
                  ]
              "192.168.1.3:8888":
                  [
                    {
                      "Address":"192.168.1.2:8888",
                      "OutBound": "false",
                    }
                  ]
            }
    3. report received message to statistics server
                    
            POST  /msgs/{msgId}
            
            Body:
            {
              "ReportPeer":"192.168.1.3:8888",
              "From":"192.168.1.2:8888"
            }
    4. get specified message's route info from statistics server
                    
            GET  /msgs/{msgId}
            
            Result:
            {
              "192.168.1.3:8888":
              [
                {
                  "ReportPeer":"192.168.1.3:8888",
                  "From":"192.168.1.2:8888"
                  "Time":"2018-12-21 00:00:05"
                }
              ]
              "192.168.1.2:8888"
              [
                {
                  "ReportPeer":"192.168.1.2:8888",
                  "From":"192.168.1.2:8888"
                  "Time":"2018-12-21 00:00:00"
                }
              ]
            }
    5. get all message's route info from statistics server
                    
            GET  /msgs/{msgId}
            
            Result:
            {
                "0x3d81b3908395ae30fedd84fa82f0069cab3ad5b88e2b8843cd9a0bfcf9b8b715":
                {
                  "192.168.1.3:8888":
                  [
                    {
                      "ReportPeer":"192.168.1.3:8888",
                      "From":"192.168.1.2:8888"
                      "Time":"2018-12-21 00:00:05"
                    }
                  ]
                  "192.168.1.2:8888"
                  [
                    {
                      "ReportPeer":"192.168.1.2:8888",
                      "From":"192.168.1.2:8888"
                      "Time":"2018-12-21 00:00:00"
                    }
                  ]
                }
            }
    
##broadcast_test_tools

Analysis the data in statistics_server, and generate the test report.

- ###usage
        $ go run test/broadcast/broadcast_test_tools.go -server [address:port] -nodes [nodeCount]
    
    **-server**: statistics server address, default localhost:8080
    
    **-nodes**: Number of the peer

- ###result check
    
    1. check the reachability of the net
    2. check the coverage of the message
    3. generate a report of the time to broadcast a message to each peer
    
##broadcast main program

A simulated p2p program

- ###usage
        $ go run tools/broadcast/main.go -peers [address:port] -server [address:port] -local_addr [address] 
    **-peers**: The peers to connect to

    **-listen**: Listen address (default: tcp://0.0.0.0:8888)

    **-server**: Statistics server address (default: localhost:8080)
    
    **-local_addr**: Local address to identify this peer

    **-path**: Address book file path (default: ./address_book.json)

    **-out**: Max num of outbound peer

    **-in**: Max num of inbound peer

    **-master**: Master peer(true: peer will send test message periodically; false: peer don't send any message)
    
- ###program action
    Master peer will broadcast trace message periodically(30s), and all slave peer will forward received trace message to neighbors.
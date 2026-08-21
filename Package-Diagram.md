```mermaid
classDiagram
    direction TB
    namespace cli {
        class Commands
        class Console
        class Pla_Util
    }
    namespace common {
        class Config
        class Firmware_Boot_Strings
        class HFID_Strings
        class MAC_Addresses
        class Octets
    }
    namespace config {
        class Pla_Util_Config
    }
    namespace net {
        class Packets
        class Packets-Device_Locators
        class Packets-Filters
        class Packets-Network_Devices
        class Packets-Pcap
        class Packets-Pcap-Devices
        class Packets-Pcap-Link_Layer_Addresses
    }
    namespace pla {
        class Messages
        class Messages-Constructors
        class Power_Line_Adapters
        class Power_Line_Adapters-Constructors
        class Power_Line_Adapters-Network
        class Power_Line_Adapter_Sets
        class To_Bounded_String
    }
    %% Use composition for child packages
    Messages *-- Messages-Constructors
    Packets *-- Packets-Device_Locators
    Packets *-- Packets-Filters
    Packets *-- Packets-Network_Devices
    Packets *-- Packets-Pcap
    Packets-Pcap *-- Packets-Pcap-Devices
    Packets-Pcap *-- Packets-Pcap-Link_Layer_Addresses
    Power_Line_Adapters *-- Power_Line_Adapters-Constructors
    Power_Line_Adapters *-- Power_Line_Adapters-Network
    %% Use association for "with" statements in package specs
    Commands --> HFID_Strings
    Commands --> MAC_Addresses
    Commands --> Power_Line_Adapters
    Commands --> Power_Line_Adapter_Sets
    Console --> Commands
    Console --> MAC_Addresses
    Console --> Power_Line_Adapters
    MAC_Addresses --> Octets
    Messages-Constructors --> HFID_Strings
    Messages-Constructors --> Octets
    Messages --> Packets
    Packets-Device_Locators --> MAC_Addresses
    Packets-Device_Locators --> Packets-Pcap-Devices
    Packets-Filters --> Packets-Pcap
    Packets-Network_Devices --> MAC_Addresses
    Packets-Network_Devices --> Packets-Pcap
    Packets --> Octets
    Packets-Pcap --> Octets
    Packets-Pcap-Devices --> Packets-Pcap-Link_Layer_Addresses
    Packets-Pcap-Link_Layer_Addresses --> Octets
    Pla_Util --> Console
    Power_Line_Adapter_Sets --> Power_Line_Adapters
    Power_Line_Adapters --> Firmware_Boot_Strings
    Power_Line_Adapters --> HFID_Strings
    Power_Line_Adapters --> MAC_Addresses
    Power_Line_Adapters --> Messages
    Power_Line_Adapters-Network --> Messages
    Power_Line_Adapters-Network --> Packets
    Power_Line_Adapters-Network --> Power_Line_Adapter_Sets
    Power_Line_Adapters --> Octets
    Power_Line_Adapters --> Packets
    To_Bounded_String --> Octets
    %% Use dependency for "with" statements in package bodies
    Commands ..> Power_Line_Adapters-Network
    Console ..> Config
    Console ..> Firmware_Boot_Strings
    Console ..> HFID_Strings
    Console ..> Pla_Util_Config
    Console ..> Power_Line_Adapter_Sets
    Messages ..> Octets
    Packets-Device_Locators ..> Packets-Pcap-Link_Layer_Addresses
    Packets-Network_Devices ..> Config
    Packets-Network_Devices ..> Packets-Device_Locators
    Packets-Network_Devices ..> Packets-Filters
    Power_Line_Adapters ..> Messages-Constructors
    Power_Line_Adapters ..> Power_Line_Adapters-Network
    Power_Line_Adapters ..> To_Bounded_String
    Power_Line_Adapters-Network ..> Packets-Network_Devices
    Power_Line_Adapters-Network ..> Power_Line_Adapters-Constructors
```

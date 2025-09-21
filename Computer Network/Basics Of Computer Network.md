# Basics Of Computer Network

## Computer Network

Connects multiple computers through communication links to share resources and deliver information

- Simplest Computer Network -> connecting two computers with a single communication link
- Largest Computer Network -> The internet (comprises of millions of interconnected networks)

### Protocol

In order to achieve interconnection and interoperation different system entities of computer entwork must comply with some mutually accepted rules during communication

A set of these rules is called a **procedure or protocol**

## Classification of Computer Networks

Based on visual or application modes of different users

- ### On Basis Of Network Sharing Service Mode

    #### Client Server Network

    #### Peer to Peer Network (P2P)

    #### Browse Server Network

    #### Hybrid Network

- ### Based On Network Nodes Distribution Ranges

    #### LAN (Local Area Network)

    A computer network that ususally spans within a range of 10km

    #### MAN (Metroploitan Area Network)

    Within a distance of 10-100km

    #### WAN (Wide Area Network)

    Distance > 1000km

### Advantages Of Having Layered Structure Of Computer Network

- Simplifies complex systems to facilitate layer by layer analysis and resolve overarching problems

- Development of standards specific to layers helps in easier understandind and revison of these standards

- Facilitates modular implementation and development as functions are designed and developed for a specific layer **(we dont need to worry about other layers)**

- Enhances scalability

- System is easier to modify and maintain

### [OSI Reference Model](/Computer%20Network/OSI%20model.md)

### Five Layer Internet Reference Model

- The OSI model is a complex model so it has been a bit simplified now from 7 to 5 layers by combining the **Presentation** and **Session** layer within the **Application layer**

### Transmission Of Data In 5 - Layer Reference Model

- #### Step 1 - Application Layer

    Data is encapsulated with the application layer protocol resulting in `application data`

- #### Step 2 - Transport Layer

    **Application data** is encapsulated with the **TCP header** resulting in the formation of `data packet/segment`

- #### Step 3 - Network Layer

    An **IP header** is then included at the network layer 

- #### Step 4 - Data Link Layer

    Here a **MAC header** is added to the packet and the resultant packet is called a `data frame`

- #### Step 5 - Physical Layer

    Data frame now reaches the ethernet card where **Ethernet header** is added and then transmitted through the physical line

    > The ethernet card provides the funtionality to both data link and physical layers

### Receiving Data

Here we go upward from **Physical layer** to **Application layer** unpacking the data layer by layer

- #### Step 1 - Physical Layer

    Here the data frames are read through hardware by the network node and are sent to the data link layer

- #### Step 2 - Data Link Layer

    Here the following things are removed:

    - physical address (MAC address)
    - frame header
    - frame trailer
    - check code

    Now the `data frame` is converted into a `data packet` which is sent to the **Network layer**

- #### Step 3 - Network Layer

    - Here we compare the **IP address of the data packet** to the **IP address of the receiving host** (computer/end device)

    - If the `IP's match` or is a `broadcast packet` then:  
        
        - IP header is `removed` 
        - The data packet is then sent to the **Transport Layer**

    - Else the data packet is `discarded`

- #### Step 4 - Transport Layer

    The transport layer does the following:

    - extracts control info such as packet sequence number
    - removes header 
    - caches the control information
    - assembles the data packet to **application data using packet sequence number** and sends to Application Layer

- #### Step 5 - Application Layer

    Here many changes can take place like decompression and decryption and **Application data** is converted into **User data**

#### Notes

- **Overarching Problem** -> Allow devices to share data reliably, efficiently and securely, reagrdless of the distance


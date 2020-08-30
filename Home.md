# RPG_Client
Documentation


## BitConverter
<details>
<summary>Child Objects!</summary>

>* [GetBytes](#GetBytes) (boolean `x`) : byte[]
>* [GetBytes](#GetBytes_0) (char `c`) : byte[]
>* [GetBytes](#GetBytes_1) (double `x`) : byte[]
>* [GetBytes](#GetBytes_2) (short `x`) : byte[]
>* [GetBytes](#GetBytes_3) (int `x`) : byte[]
>* [GetBytes](#GetBytes_4) (long `x`) : byte[]
>* [GetBytes](#GetBytes_5) (float `x`) : byte[]
>* [GetBytes](#GetBytes_6) (String `x`) : byte[]
>* [doubleToInt64Bits](#doubleToInt64Bits) (double `x`) : long
>* [int64BitsToDouble](#int64BitsToDouble) (long `x`) : double
>* [toBoolean](#toBoolean) (byte[] `bytes`, int `index`) : boolean
>* [toChar](#toChar) (byte[] `bytes`, int `index`) : char
>* [toDouble](#toDouble) (byte[] `bytes`, int `index`) : double
>* [toInt16](#toInt16) (byte[] `bytes`, int `index`) : short
>* [toInt32](#toInt32) (byte[] `bytes`, int `index`) : int
>* [toInt64](#toInt64) (byte[] `bytes`, int `index`) : long
>* [toSingle](#toSingle) (byte[] `bytes`, int `index`) : float
>* [toString](#toString_0) (byte[] `bytes`) : String
>* [toByteArray](#toByteArray) (byte[] `bytes`) : Byte[]
>* [tobyteArray](#tobyteArray) (Byte[] `Bytes`) : byte[]



>### GetBytes
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte[] | static | boolean `x`
>
>
>
>    
>### <a name="GetBytes_0"></a>GetBytes
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte[] | static | char `c`
>
>
>
>    
>### <a name="GetBytes_1"></a>GetBytes
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte[] | static | double `x`
>
>
>
>    
>### <a name="GetBytes_2"></a>GetBytes
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte[] | static | short `x`
>
>
>
>    
>### <a name="GetBytes_3"></a>GetBytes
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte[] | static | int `x`
>
>
>
>    
>### <a name="GetBytes_4"></a>GetBytes
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte[] | static | long `x`
>
>
>
>    
>### <a name="GetBytes_5"></a>GetBytes
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte[] | static | float `x`
>
>
>
>    
>### <a name="GetBytes_6"></a>GetBytes
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte[] | static | String `x`
>
>
>
>    
>### doubleToInt64Bits
>
>Type | Identifier | Parameter
>--- | --- | ---
>long | static | double `x`
>
>
>
>    
>### int64BitsToDouble
>
>Type | Identifier | Parameter
>--- | --- | ---
>double | static | long `x`
>
>
>
>    
>### toBoolean
>
>Type | Identifier | Parameter
>--- | --- | ---
>boolean | static | byte[] `bytes`
>&nbsp; | &nbsp; | int `index`
>
>
>
>    
>### toChar
>
>Type | Identifier | Parameter
>--- | --- | ---
>char | static | byte[] `bytes`
>&nbsp; | &nbsp; | int `index`
>
>
>
>    
>### toDouble
>
>Type | Identifier | Parameter
>--- | --- | ---
>double | public | byte[] `bytes`
>&nbsp; | &nbsp; | int `index`
>
>
>
>    
>### toInt16
>
>Type | Identifier | Parameter
>--- | --- | ---
>short | static | byte[] `bytes`
>&nbsp; | &nbsp; | int `index`
>
>
>
>    
>### toInt32
>
>Type | Identifier | Parameter
>--- | --- | ---
>int | static | byte[] `bytes`
>&nbsp; | &nbsp; | int `index`
>
>
>
>    
>### toInt64
>
>Type | Identifier | Parameter
>--- | --- | ---
>long | static | byte[] `bytes`
>&nbsp; | &nbsp; | int `index`
>
>
>
>    
>### toSingle
>
>Type | Identifier | Parameter
>--- | --- | ---
>float | static | byte[] `bytes`
>&nbsp; | &nbsp; | int `index`
>
>
>
>    
>### <a name="toString_0"></a>toString
>
>Type | Identifier | Parameter
>--- | --- | ---
>String | static | byte[] `bytes`
>
>
>
>    
>### toByteArray
>
>Type | Identifier | Parameter
>--- | --- | ---
>Byte[] | static | byte[] `bytes`
>
>
>
>    
>### tobyteArray
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte[] | static | Byte[] `Bytes`
>
>
>
>    
</details>

---

## Client
<details>
<summary>Child Objects!</summary>

>* [setClientEventCallback](#setClientEventCallback) ([ClientEventCallback](#ClientEventCallback) `_clientEventCallback`) : void
>* [getClientEventCallback](#getClientEventCallback) () : [ClientEventCallback](#ClientEventCallback)
>* [getPacketHandler](#getPacketHandler) (int `id`) : [PacketHandler](#PacketHandler)
>* [addPacketHandler](#addPacketHandler) (int `id`, [PacketHandler](#PacketHandler) `packetHandler`) : void
>* [addPacketHandlers](#addPacketHandlers) (Map<Integer,  PacketHandler> `_packetHandlers`) : void
>* [removePacketHandler](#removePacketHandler) (int `id`) : void
>* [new_Client](#new_Client) () : constructor
>* [Connect](#Connect) (String `_ip`, int `_port`) : void
>* [SendTCPData](#SendTCPData) ([Packet](#Packet) `_packet`) : void
>* [ExecuteOnMainThread](#ExecuteOnMainThread) (Runnable `runnable`) : void
>* [ClientEventCallback](#ClientEventCallback) : interface
>>* [OnConnectionToServer](#OnConnectionToServer) () : void
>>* [OnTCPDisconnect](#OnTCPDisconnect) () : void
>>* [OnDisconnect](#OnDisconnect) () : void
>>* [OnReceiveTCPPacket](#OnReceiveTCPPacket) ([Packet](#Packet) `packet`) : void
>>* [OnDispatchTCPPacket](#OnDispatchTCPPacket) ([Packet](#Packet) `packet`) : void
>* [PacketHandler](#PacketHandler) : interface
>>* [callback](#callback) ([Packet](#Packet) `_packet`) : void
>* [connected](#connected) : boolean
>* [ip](#ip) : String
>* [port](#port) : int
>* [ID](#ID) : int
>* [tcp](#tcp) : [TCPClient](#TCPClient)
>* [clientEventCallback](#clientEventCallback) : [ClientEventCallback](#ClientEventCallback)



>### setClientEventCallback
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | [ClientEventCallback](#ClientEventCallback) `_clientEventCallback`
>
>
>
>    
>### getClientEventCallback
>
>Type | Identifier | Parameter
>--- | --- | ---
>[ClientEventCallback](#ClientEventCallback) | public | &nbsp;
>
>
>
>    
>### getPacketHandler
>
>Type | Identifier | Parameter
>--- | --- | ---
>[PacketHandler](#PacketHandler) | public | int `id`
>
>
>
>    
>### addPacketHandler
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | int `id`
>&nbsp; | &nbsp; | [PacketHandler](#PacketHandler) `packetHandler`
>
>
>
>    
>### addPacketHandlers
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | Map<Integer,  PacketHandler> `_packetHandlers`
>
>
>
>    
>### removePacketHandler
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | int `id`
>
>
>
>    
>### new_Client
>
>Type | Identifier | Parameter
>--- | --- | ---
>constructor | public | &nbsp;
>
>
>
>    
>### Connect
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | String `_ip`
>&nbsp; | &nbsp; | int `_port`
>
>
>
>    
>### SendTCPData
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | private | [Packet](#Packet) `_packet`
>
>
>
>    
>### ExecuteOnMainThread
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | Runnable `runnable`
>
>
>
>    
>### ClientEventCallback
>
>Type | Identifier 
>--- | --- 
>interface | public
>&nbsp; | static
>
>
>
><details>
><summary>Child Objects!</summary>
>
>
>>### OnConnectionToServer
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | &nbsp;
>>
>>
>>
>>    
>>### OnTCPDisconnect
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | &nbsp;
>>
>>
>>
>>    
>>### OnDisconnect
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | &nbsp;
>>
>>
>>
>>    
>>### OnReceiveTCPPacket
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [Packet](#Packet) `packet`
>>
>>
>>
>>    
>>### OnDispatchTCPPacket
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [Packet](#Packet) `packet`
>>
>>
>>
>>    
>
>---
></details>
>
>    
>### PacketHandler
>
>Type | Identifier 
>--- | --- 
>interface | public
>&nbsp; | static
>
>
>
><details>
><summary>Child Objects!</summary>
>
>
>>### callback
>>
>>Type | Identifier | Parameter
>>--- | --- | ---
>>void | &nbsp; | [Packet](#Packet) `_packet`
>>
>>
>>
>>    
>
>---
></details>
>
>    
>### connected
>
>Type | Identifier 
>--- | --- 
>boolean | private
>
>
>
>    
>### ip
>
>Type | Identifier 
>--- | --- 
>String | public
>
>
>
>    
>### port
>
>Type | Identifier 
>--- | --- 
>int | public
>
>
>
>    
>### ID
>
>Type | Identifier 
>--- | --- 
>int | public
>
>
>
>    
>### tcp
>
>Type | Identifier 
>--- | --- 
>[TCPClient](#TCPClient) | public
>
>
>
>    
>### clientEventCallback
>
>Type | Identifier 
>--- | --- 
>[ClientEventCallback](#ClientEventCallback) | private
>
>
>
>    
</details>

---

## Packet
<details>
<summary>Child Objects!</summary>

>* [ReadByte](#ReadByte) () : byte
>* [ReadBytes](#ReadBytes) (int `_length`) : byte[]
>* [ReadShort](#ReadShort) () : short
>* [ReadInt](#ReadInt) () : int
>* [ReadLong](#ReadLong) () : long
>* [ReadFloat](#ReadFloat) () : float
>* [ReadBoolean](#ReadBoolean) () : boolean
>* [ReadString](#ReadString) () : String
>* [toString](#toString_0) () : String
>* [bytesToHex](#bytesToHex) (byte[] `bytes`) : String
>* [close](#close) () : void
>* [Length](#Length) () : return
>* [buffer](#buffer) : List<Byte>
>* [readPos](#readPos) : int
>* [disposed](#disposed) : boolean



>### ReadByte
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte | public | &nbsp;
>
>
>
>    
>### ReadBytes
>
>Type | Identifier | Parameter
>--- | --- | ---
>byte[] | public | int `_length`
>
>
>
>    
>### ReadShort
>
>Type | Identifier | Parameter
>--- | --- | ---
>short | public | &nbsp;
>
>
>
>    
>### ReadInt
>
>Type | Identifier | Parameter
>--- | --- | ---
>int | public | &nbsp;
>
>
>
>    
>### ReadLong
>
>Type | Identifier | Parameter
>--- | --- | ---
>long | public | &nbsp;
>
>
>
>    
>### ReadFloat
>
>Type | Identifier | Parameter
>--- | --- | ---
>float | public | &nbsp;
>
>
>
>    
>### ReadBoolean
>
>Type | Identifier | Parameter
>--- | --- | ---
>boolean | public | &nbsp;
>
>
>
>    
>### ReadString
>
>Type | Identifier | Parameter
>--- | --- | ---
>String | public | &nbsp;
>
>
>
>    
>### <a name="toString_0"></a>toString
>
>Type | Identifier | Parameter
>--- | --- | ---
>String | public | &nbsp;
>
>
>
>    
>### bytesToHex
>
>Type | Identifier | Parameter
>--- | --- | ---
>String | static | byte[] `bytes`
>
>
>
>    
>### close
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | &nbsp;
>
>
>
>    
>### Length
>
>Type | Identifier | Parameter
>--- | --- | ---
>return | &nbsp; | &nbsp;
>
>
>
>    
>### buffer
>
>Type | Identifier 
>--- | --- 
>List<Byte> | private
>
>
>
>    
>### readPos
>
>Type | Identifier 
>--- | --- 
>int | private
>
>
>
>    
>### disposed
>
>Type | Identifier 
>--- | --- 
>boolean | private
>
>
>
>    
</details>

---

## TCPClient
<details>
<summary>Child Objects!</summary>

>* [new_TCPClient](#new_TCPClient) ([Client](#Client) `_client`) : constructor
>* [Connect](#Connect) (Socket `_socket`) : void
>* [ReadData](#ReadData) () : void
>* [HandleData](#HandleData) (byte[] `_data`) : boolean
>* [SendData](#SendData) ([Packet](#Packet) `_packet`) : void
>* [Disconnect](#Disconnect) () : void
>* [client](#client) : [Client](#Client)
>* [socket](#socket) : Socket
>* [receivedData](#receivedData) : [Packet](#Packet)
>* [stream](#stream) : InputStream
>* [connected](#connected) : boolean
>* [receiveBufferSize](#receiveBufferSize) : int



>### new_TCPClient
>
>Type | Identifier | Parameter
>--- | --- | ---
>constructor | public | [Client](#Client) `_client`
>
>
>
>    
>### Connect
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | Socket `_socket`
>
>
>
>    
>### ReadData
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | &nbsp;
>
>
>
>    
>### HandleData
>
>Type | Identifier | Parameter
>--- | --- | ---
>boolean | private | byte[] `_data`
>
>
>
>    
>### SendData
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | [Packet](#Packet) `_packet`
>
>
>
>    
>### Disconnect
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | &nbsp;
>
>
>
>    
>### client
>
>Type | Identifier 
>--- | --- 
>[Client](#Client) | public
>
>
>
>    
>### socket
>
>Type | Identifier 
>--- | --- 
>Socket | private
>
>
>
>    
>### receivedData
>
>Type | Identifier 
>--- | --- 
>[Packet](#Packet) | private
>
>
>
>    
>### stream
>
>Type | Identifier 
>--- | --- 
>InputStream | private
>
>
>
>    
>### connected
>
>Type | Identifier 
>--- | --- 
>boolean | private
>
>
>
>    
>### receiveBufferSize
>
>Type | Identifier 
>--- | --- 
>int | public
>
>
>
>    
</details>

---

## ThreadManager
<details>
<summary>Child Objects!</summary>

>* [ExecuteOnMainThread](#ExecuteOnMainThread) (Runnable `runnable`) : void
>* [UpdateMain](#UpdateMain) () : void



>### ExecuteOnMainThread
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | Runnable `runnable`
>
>
>
>    
>### UpdateMain
>
>Type | Identifier | Parameter
>--- | --- | ---
>void | public | &nbsp;
>
>
>
>    
</details>
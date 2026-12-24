# OSI-Model
OSI Model is a reference model that explains how data is transferred from one computer to another over a network. <br>
OSI have 7 layer.
| OSI Layer | Function |
|---|---|
| 7. Application | Provides network services to users. |
| 6. Presentation | Handles data translation, encryption, and compression. |
| 5. Session | Manages communication sessions between devices. |
| 4. Transport | Provides end-to-end data delivery. |
| 3. Network | Handles IP addressing and routing. |
| 2. Data Link | Handles MAC addressing and data framing. |
| 1. Physical | Handles cables, signals, and transmission of bits. |

<br>

<img width="1709" height="927" alt="image" src="https://github.com/user-attachments/assets/ec4652a6-fa54-4a55-a19e-f8d59b5ac731" />
<br>

# 7. Application Layer
The Application Layer provides network services directly to end-user applications.
<br>

<img width="1477" height="793" alt="image" src="https://github.com/user-attachments/assets/e6c26c91-59b7-455c-9c17-1f37394d2e4d" />
<br>

Examples of protocols:
- HTTP
- FTP
- SMTP
- DNS
<br>

# 6. Presentation Layer
The Presentation Layer is responsible for data translation, encryption, decryption and compression.
<br>

<img width="1463" height="803" alt="image" src="https://github.com/user-attachments/assets/4d5ea473-5a83-429f-ad88-e39ef6696a03" />
<br>
  
# 5. Session Layer
The Session Layer establishes, manages and terminates communication sessions between applications.
<br>

<img width="1247" height="640" alt="image" src="https://github.com/user-attachments/assets/bf36964b-2d98-45f6-b754-1fab23edc33a" />
<br>

# 4. Transport Layer
- It provides end-to-end data delivery and flow control. <br>
Ye layer ensure karti hai ki data properly destination tak pahunche.
<br>

<img width="1759" height="935" alt="image" src="https://github.com/user-attachments/assets/6e4933c8-a0a8-48cc-bd0c-bf7141e33ddc" />
<br>

Important protocols:
- TCP
- UDP
<br>

Two important protocols: <br>
- TCP: Reliable data delivery.  <br>
- UDP: Faster communication, but delivery guarantee nahi hoti. 
<br>

# 3. Network Layer
- The Network Layer is responsible for logical addressing and routing packets from source to destination across different networks.<br>
Ye layer decide karti hai ki data ko source se destination tak kis route se bhejna hai.
<br>

<img width="1705" height="925" alt="image" src="https://github.com/user-attachments/assets/71615d32-df72-4dce-8338-f16dd7ef7764" />
<br>

Important protocols:
- IPv4
- IPv6
<br>

## Difference b/w MAC address vs IP Address 
<br>

# 2. Data Link Layer
- The Data Link Layer provides node-to-node delivery and is responsible for framing, physical addressing and error detection.<br>
Ye layer directly connected devices ke beech data transfer karne mein help karti hai.
<br>

<img width="1709" height="929" alt="image" src="https://github.com/user-attachments/assets/9de8e7ae-6442-44ad-a6e0-5ab6fcd4d376" />
<br>

<img width="1706" height="919" alt="image" src="https://github.com/user-attachments/assets/6415bc11-b4a8-4a14-94c6-912706715f40" />
<br>

# 1. Physical Layer 
The Physical Layer is responsible for transmitting raw bits over a physical communication medium.<br>
- Ye OSI model ki lowest layer hai. Iska kaam 0 aur 1 ko physical medium ke through transmit karna hai.<br>
- Ye actual physical medium ke through data ko electrical, optical ya radio signals mein transfer karti hai.
<br>

<img width="1730" height="907" alt="image" src="https://github.com/user-attachments/assets/28d129fa-41b9-4a1b-a6f2-05e31810f13f" />
<br>


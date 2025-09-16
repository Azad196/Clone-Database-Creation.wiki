# In VM1/Server1

## 1. Set listener

<img width="997" height="727" alt="image" src="https://github.com/user-attachments/assets/f24ec5a7-3087-49c7-af62-ac27f3385e8e" />

.

<img width="637" height="107" alt="image" src="https://github.com/user-attachments/assets/a0d50b55-0770-4c75-a500-30861d390ed1" />

.

<img width="812" height="652" alt="image" src="https://github.com/user-attachments/assets/a4ba6bb0-b800-4d85-9127-479360072884" />

.

<img width="770" height="647" alt="image" src="https://github.com/user-attachments/assets/4a4dd5d8-9507-4341-bc32-aa26e2867f61" />


## 2. Backup databse plus archivelog

<img width="858" height="742" alt="image" src="https://github.com/user-attachments/assets/395a9912-9115-45cc-aace-869c58ff0872" />

## 3. transfer password file to VM2/Server2

<img width="1396" height="227" alt="image" src="https://github.com/user-attachments/assets/a42d506c-0621-4caf-93e5-a58d6a116eae" />


# In VM2/Server2

## 1. Install linux

## Fresh new Oracle Linux installed

## 2. Install 19c oracle (set pre-requisite for 19c)

## Oracle 19c installed.

## 3. vi /etc/oratab

<img width="406" height="25" alt="image" src="https://github.com/user-attachments/assets/317cfa15-2ab5-42b0-9591-c464f7302562" />

.

<img width="587" height="156" alt="image" src="https://github.com/user-attachments/assets/7c7328b7-68ed-4c66-bf60-3bf5aa79e1cb" />

## 4. Ping tns

<img width="628" height="77" alt="image" src="https://github.com/user-attachments/assets/d31ce500-3b75-45cd-a729-d93dbd5b0b94" />

.

<img width="311" height="25" alt="image" src="https://github.com/user-attachments/assets/7267f4c2-79b7-463c-bbda-192bd998a54c" />

.

<img width="837" height="660" alt="image" src="https://github.com/user-attachments/assets/276e0945-3c9f-4924-b9eb-608facb21b19" />

.

<img width="1902" height="326" alt="image" src="https://github.com/user-attachments/assets/2ca1e55c-4c14-4724-be83-c80056b0483d" />

## 5. Copy password file to dbs location as well as rename to the clone database.

<img width="1162" height="226" alt="image" src="https://github.com/user-attachments/assets/da768bc4-03b3-4d31-9b0c-e585f88a773c" />

.

<img width="942" height="130" alt="image" src="https://github.com/user-attachments/assets/868cf8a0-2365-48a0-b3b6-ead090953970" />

.

<img width="762" height="182" alt="image" src="https://github.com/user-attachments/assets/68c80a0e-5d3f-4809-8587-a02712ab17bc" />


## 6. 

<img width="468" height="25" alt="image" src="https://github.com/user-attachments/assets/d600f2b7-98d2-44c0-9817-f9e0ea2986d9" />

.

<img width="377" height="185" alt="image" src="https://github.com/user-attachments/assets/4e1a504d-9cd1-485e-874b-f49c11ada808" />


## 7. Create adump, control01 and control02 locations

<img width="1655" height="82" alt="image" src="https://github.com/user-attachments/assets/55c1c973-62fd-4869-b266-75499762f6da" />


## 8. Startup to NOMOUNT mode

<img width="908" height="212" alt="image" src="https://github.com/user-attachments/assets/7fff863d-5d77-4024-8cc7-1e99eaa217b1" />

.

<img width="552" height="241" alt="image" src="https://github.com/user-attachments/assets/23e7261d-c04a-4461-b754-05292de9753d" />


## 9. Enter into RMAN to create clone database

<img width="1007" height="322" alt="image" src="https://github.com/user-attachments/assets/db30c4eb-386f-4d96-aa11-625e25410c7f" />

.

<img width="672" height="142" alt="image" src="https://github.com/user-attachments/assets/28d03e73-d427-48e8-97a7-4f4972a38c3c" />

.

<img width="1633" height="777" alt="image" src="https://github.com/user-attachments/assets/ecd94da4-8af0-48d0-b309-5c2a4b2387af" />

.

<img width="1288" height="822" alt="image" src="https://github.com/user-attachments/assets/c2a77134-17dc-47e2-8ecb-1ed77ce2c3ca" />


## To verify,

<img width="985" height="645" alt="image" src="https://github.com/user-attachments/assets/5b5f2870-7d36-424b-9e2a-547e3e6b3a00" />

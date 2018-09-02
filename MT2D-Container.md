MT2D Container is a way of storing multiple files into a single one, with encryption support.

NOTE: It's planned that the Container struct will get a huge change, where all the loaded files datas are not going to be directly stored under the memory, instead, it'll be cached where the files are on the storage and when requested, this file will get loaded to the memory, with that the following functions are going to be added in the future:
* BYTE * MT2D_Container_Get_Data(int ID, bool needDecryption): the turn a new array of bytes containing the decrypted data.
* void MT2D_Container_Update_Data(char *Name, BYTE *Data, int Lenght, bool shouldEncrypt): replaces the previous contained file on storage by the given file and encrypt it using the last public key stored in memory.
*void MT2D_Container_Export_Memory_Container_To_File(int ID, char* containerPath, bool shouldEncrypt)

Here are the function definitions:

* MT2D_Container_Get_FileId: return the ID of a file by the given name
* MT2D_Container_Get_FileLength: return the size of the file of the given ID
* MT2D_Container_Get_FilePadding: return the padding of the given file ID
* MT2D_Container_Get_FileData: return a copy of the data inside the container
* MT2D_Container_Get_FileName_By_ID: return the pointer of the name of a file form the given ID.
* MT2D_Container_Init: Start the container system
* MT2D_Container_Clear: Removes all the cached info inside the container system.
* MT2D_Container_Load_File: Load a container file and cache all their files inside the container system.
* MT2D_Container_Load_File_From_Memory: Loads a file from memory to be stored inside the cotainer struct.
* MT2D_Container_Save: Saves all the loaded files into a file.
* MT2D_Container_Decode_File: <!>To be removed, Decode a file using the last public key stored on memory and saves the decoded file on memory.
* MT2D_Container_Encode_File: <!>To be removed, Encode a file using the last public key stored on memory and saves the encoded file on memory.
* MT2D_Container_Password_Init: Start the public key struct.
* MT2D_Container_Password_Reset: Remove the previous public key from the memory.
* MT2D_Container_Password_AddKey: Adds a new password key, you can call this function as many times as you want and it'll increase the complexity of your public key.
* MT2D_Container_Count_Files: Counts the amount of files linked to MT2D Container

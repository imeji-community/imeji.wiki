## Description

imeji supports currently 3 types of storage: 

  * **internal**: The files are stored on the local server as defined in the property "imeji.storage.path": see the [imeji Properties](Install#properties)
  * **escidoc**: The files are stored in eSciDoc. eSciDoc must be installed and the eSciDoc properties must be set: see the [imeji Properties](Install#properties)
  * **external**: This storage can only be used to read files from external website. Note that the files need to be public.
The storage used by imeji is defined by the property "imeji.storage.name". The default value is "internal". 

## Architecture

### Class diagram

![Functionalities_Imeji_storage_class_diagram](https://github.com/imeji-community/community-blog/blob/master/media-binaries/Functionalities_Imeji_storage_class_diagram.png)

### Sequence diagrams

#### Upload

![Functionalities_Storage_upload_sequence_diagram](https://github.com/imeji-community/community-blog/blob/master/media-binaries/Functionalities_Storage_upload_sequence_diagram.png)

#### Read

![Functionalities_Storage_read_sequence_diagram](https://github.com/imeji-community/community-blog/blob/master/media-binaries/Functionalities_Storage_read_sequence_diagram.png)
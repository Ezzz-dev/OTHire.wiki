### How to use [Remere's Map Editor](https://github.com/hjnilsson/rme/releases/latest) in this OTServ

1. Download the following `.zip` containing `clients.xml` & Remere's `760` files (**Do not use the OTB in your server data pack**) http://otland.net/attachments/rme_data-zip.27257/
2. Opens your `data` folder inside RME folder and replace the files, both `clients.xml` and anything inside `760` folder.
3. Open your map or create a new one.
4. Go to `Map` -> `Properties` -> `Map Version` -> Select `0.6.0`, then `Client Version` -> `7.60`
5. Save

- obs.: clients.xml is actually the simple edit of changing this line from the file https://github.com/hjnilsson/rme/blob/02b2f61288cd04c9b40c8ed89ba6b36c3e065914/data/clients.xml#L113 from `<otbm version="1"/>` to `<otbm version="2"/>`
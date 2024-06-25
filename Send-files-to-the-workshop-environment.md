## Sending files to your container

Once inside the Docker container, you will be in the `/home/user/workshop` directory.  This is a bind mount to the `SMBE2024WORKSHOP` directory on your host machine.  Any files you create or edit in this directory will be available on your host machine and vice versa.

To copy files to your container to work with, put them inside the `SMBE2024WORKSHOP` directory on your host OS, and they will appear in the container.

This also means that any work you do to files in the container in the `/home/user/workshop` path will persist after you close down the container.  So you can work on a notebook and save it, and when you reopen the container, the notebook will still be there.
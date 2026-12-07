# 19CS416-CS-Ex-3-Linux-Commands

**Linux** is an open-source operating system, and its kernel is the heart of the OS, facilitating communication between hardware and software. One of the key advantages of Linux is its customizability; developers can modify the Linux kernel to create their own tailored operating systems.

## Linux Commands

Linux commands are executed in the terminal, which is case-sensitive. This guide covers some basic and advanced commands used in Linux.

### 1. `ls` Command

The `ls` command is used to display a list of contents in a directory.

**Syntax:** 
```bash
ls
```

**Output:**
<img width="403" height="244" alt="639459502-467e9cd8-516a-413e-82a3-585e0a73f9e1" src="https://github.com/user-attachments/assets/a285c4eb-4565-4893-8b9f-b96932eb5b9d" />
<img width="1042" height="83" alt="710071222-2cb75a10-3e11-4eab-8da1-d4f1a63a03c4" src="https://github.com/user-attachments/assets/014bba66-e00a-4fff-96b2-d89951b402e2" />

### 2. `pwd` Command

The `pwd` command displays the location of the current working directory.

**Syntax:**
```bash
pwd
```

**Output:**
<img width="764" height="148" alt="639459956-5c6bc406-e290-469d-9d09-e507ce830c78" src="https://github.com/user-attachments/assets/9f0ca278-77c7-4657-b679-3414d8e4206e" />
<img width="403" height="244" alt="639459502-467e9cd8-516a-413e-82a3-585e0a73f9e1" src="https://github.com/user-attachments/assets/f4c77e4c-ecb6-42a4-9c47-b3098485b14a" />

### 3. `mkdir` Command

The `mkdir` command is used to create a new directory.

**Syntax:**
```bash
mkdir <directory_name>
```

**Output:**

### 4. `rmdir` Command

The `rmdir` command is used to delete a directory.

**Syntax:**
```bash
rmdir <directory_name>
```

**Output:**
<img width="831" height="224" alt="639460304-29ed8117-39de-48fe-951d-50eef8182ff1" src="https://github.com/user-attachments/assets/ef2073a5-8387-4782-a5b8-6d4ccaf8f3d4" />

### 5. `cd` Command

The `cd` command is used to change the current directory.

**Syntax:**
```bash
cd <directory_name>
```

**Output:**
<img width="542" height="184" alt="639460619-2062a1cc-8124-4e5d-a7cb-38ce1d27d83e" src="https://github.com/user-attachments/assets/5fd9c6a7-5922-4289-9a2d-153871b46f4f" />

### 6. `cat` Command

The `cat` command is used to create, display, and concatenate files.

**Syntax:**
```bash
cat [OPTION]... [FILE]...
```

**Output:**
<img width="344" height="194" alt="639461019-447e6bcc-56b2-4427-afce-7c869d735fa2" src="https://github.com/user-attachments/assets/b84ab5ed-96a2-4246-b9b7-c1f2fe049182" />

### 7. `cp` Command

The `cp` command is used to copy files or directories.

**Syntax:**
```bash
cp <source_file> <destination_file>
```

**Output:**
<img width="299" height="197" alt="639461515-6d0f12d4-9e2f-4864-ae72-661a6a15e1f5" src="https://github.com/user-attachments/assets/97d7db7f-94ba-4c58-8243-99407bc87b34" />

### 8. `gedit` Command

`gedit` is a general-purpose text editor used to create and edit text files.

**Syntax:**
```bash
gedit <file_name>
```

**Output:**
<img width="457" height="70" alt="639462080-4bc983e7-18aa-4d2b-95b9-ac328fcf07a3" src="https://github.com/user-attachments/assets/9192bf8a-a6c6-49da-ab48-f90909b617bb" />

### 9. `su` Command

The `su` command provides administrative access to another user.

**Syntax:**
```bash
su <username>
```

**Output:**
<img width="469" height="178" alt="639462801-421431ad-a4d6-4035-9340-491aeacc6260" src="https://github.com/user-attachments/assets/0125848c-006f-4f77-94e4-5ccbfd86ce42" />

### 10. `mv` Command

The `mv` command is used to move a file or directory from one location to another.

**Syntax:**
```bash
mv <file_name> <directory_path>
```

**Output:**
<img width="555" height="79" alt="639466640-c1b0c5a8-460a-4368-ad7f-086aad9aeeeb" src="https://github.com/user-attachments/assets/3c1f13e4-e068-4015-81b8-95aff9d72355" />
<img width="646" height="568" alt="639463390-1170e4c1-17ed-4b7a-8e0c-68430f7203d0" src="https://github.com/user-attachments/assets/b97d44e6-e46a-4ce1-b967-075aaf6be021" />

### 11. `rename` Command

The `rename` command is used to rename files.

**Syntax:**
```bash
rename 's/old-name/new-name/' <files>
```

**Output:**

### 12. `head` Command

The `head` command displays the first 10 lines of a file.

**Syntax:**
```bash
head <file_name>
```

**Output:**
<img width="672" height="449" alt="639466982-42c12f7c-232f-4209-89e7-4d8efc82e143" src="https://github.com/user-attachments/assets/6acc8e34-22c0-41fc-8da9-3431054ebceb" />

### 13. `tail` Command

The `tail` command displays the last 10 lines of a file.

**Syntax:**
```bash
tail <file_name>
```

**Output:**
<img width="726" height="454" alt="639467224-e322f684-0844-4a7b-8416-bdf9036d41e1" src="https://github.com/user-attachments/assets/e7850ae6-c097-437b-a5e0-cd45e950ab78" />

### 14. `id` Command

The `id` command displays the user ID (UID) and group ID (GID).

**Syntax:**
```bash
id
```

**Output:**
<img width="485" height="116" alt="639467701-39c52784-1d3b-43fd-aa44-7c161f6b6b95" src="https://github.com/user-attachments/assets/6b654b60-fd70-48d9-939c-f437f2f5ba64" />

### 15. `grep` Command

The `grep` command is used to search for a pattern within files.

**Syntax:**
```bash
command | grep <search_word>
```

**Output:**
<img width="956" height="116" alt="639467427-6caa7713-f7f1-4d63-8f6c-ef89ca01e78c" src="https://github.com/user-attachments/assets/686b87f5-28ef-4d34-82c6-501d9d65e9a8" />
<img width="368" height="68" alt="639469882-4654c44d-bdeb-4553-b5b2-954dbd219a75" src="https://github.com/user-attachments/assets/70ac42f4-4328-445d-8817-a7623fe030a9" />
<img width="314" height="91" alt="639471075-52f05da3-779c-4d73-b094-dc5a4e218a7d" src="https://github.com/user-attachments/assets/343650ea-29b1-4162-809d-fbd608cc06a6" />
<img width="368" height="68" alt="639469882-4654c44d-bdeb-4553-b5b2-954dbd219a75" src="https://github.com/user-attachments/assets/5c2407b2-f27b-44e2-9750-1385f64c494a" />
<img width="286" height="80" alt="639469014-ea109067-ad34-4a48-a763-cd26ab918add" src="https://github.com/user-attachments/assets/d650824f-d957-4978-b840-61c84a994802" />

### 16. `tr` Command

The `tr` command is used to translate or delete characters.

**Syntax:**
```bash
command | tr <old> <new>
```

**Output:**

### 17. `chmod` Command

The `chmod` command is used to change the access mode (permissions) of a file.

**Syntax:**
```bash
chmod <options> <permissions> <file_name>
```

**Output:**

### 18. `tar` Command

The `tar` command is used to create or extract archive files.

**Syntax:**
```bash
tar [options] [archive-file] [files_to_archive]
```

**Output:**
<img width="314" height="91" alt="639471075-52f05da3-779c-4d73-b094-dc5a4e218a7d" src="https://github.com/user-attachments/assets/7451ae04-d560-4768-b7cc-1061ca0e2ef9" />
<img width="571" height="159" alt="image" src="https://github.com/user-attachments/assets/b77f6209-e3ce-4c63-bb7c-ddc561f09435" />

### 19. `chown` Command

The `chown` command is used to change the ownership of a file.

**Syntax:**
```bash
chown <owner_name> <file_name>
```

**Output:**
<img width="628" height="181" alt="image" src="https://github.com/user-attachments/assets/2d15c5be-449f-4005-ae68-c7c5c7334529" />

### 20. `make` Command

The `make` command is used to build and maintain groups of programs.

**Syntax:**
```bash
make [-f makefile] [options] [targets]
```

**Output:**
<img width="788" height="313" alt="639472805-98ea5fa6-cd70-4bd1-8a84-eb9a539681cd" src="https://github.com/user-attachments/assets/68757ef4-a324-4b48-a7f0-01226018179e" />
<img width="1101" height="406" alt="image" src="https://github.com/user-attachments/assets/3605e0c7-173f-4346-8cc4-29d13d6b4586" />

### 21. `ifconfig` Command

The `ifconfig` command is used to configure network interfaces.

**Syntax:**
```bash
ifconfig [options] [interface]
```

**Output:**
<img width="1576" height="625" alt="image" src="https://github.com/user-attachments/assets/30b4f1ef-139f-4637-918f-9f1a4197e694" />

### 22. `chmod 777` Command

The `chmod 777` command gives read, write, and execute permissions to the owner, group, and others.

**Syntax:**
```bash
chmod 777 <file_name>
chmod -R 777 /path/to/file/or/folder
```

**Output:**
<img width="604" height="169" alt="image" src="https://github.com/user-attachments/assets/50d39722-f261-43bc-953c-ac121ec7fcff" />

### 23. `host` Command

The `host` command is used to display the IP address for a given domain name.

**Syntax:**
```bash
host <domain_name> or <ip_address>
```

**Output:**
<img width="1842" height="232" alt="image" src="https://github.com/user-attachments/assets/24628a37-403c-4a62-84c3-13cf635959c7" />

### 24. `gzip` Command

The `gzip` command is used to compress files, replacing the original file with a compressed one with a `.gz` extension.

**Syntax:**
```bash
gzip <file1> <file2> <file3>...
```

**Output:**
<img width="1138" height="474" alt="image" src="https://github.com/user-attachments/assets/b92016eb-adff-46cd-8767-ebb174448a18" />

### 25. `sort` Command

The `sort` command is used to sort the contents of a file alphabetically.

**Syntax:**
```bash
sort <file_name>
```

**Output:**
<img width="610" height="369" alt="image" src="https://github.com/user-attachments/assets/f3a84d68-4e6d-4c00-bc66-1f83b5d41902" />

### 26. `cal` Command

The `cal` command displays the current month's calendar with the current date highlighted.

**Syntax:**
```bash
cal
```

**Output:**
<img width="605" height="332" alt="image" src="https://github.com/user-attachments/assets/2edd1c39-1398-4c72-b5f5-2f1b0879754a" />

### 27. `clear` Command

The `clear` command clears the terminal screen.

**Syntax:**
```bash
clear
```

**Output:**
<img width="556" height="76" alt="image" src="https://github.com/user-attachments/assets/58f1fafb-9551-4185-9f8c-cf675519818a" />

### 28. `mail` Command

The `mail` command is used to send emails from the command line.

**Syntax:**
```bash
mail
```

**Output:**
<img width="1561" height="436" alt="image" src="https://github.com/user-attachments/assets/91ff08fb-e472-4bf2-b227-e6c90d63b0cb" />

### 29. `df` Command

The `df` command displays the disk space usage of file systems.

**Syntax:**
```bash
df
```

**Output:**
<img width="1886" height="590" alt="image" src="https://github.com/user-attachments/assets/fa7a010a-27cd-4b29-b395-1b02732ea848" />

### 30. `find` Command

The `find` command is used to search for files in a directory hierarchy.

**Syntax:**
```bash
find <directory> -name <file_name>
```

**Output:**
<img width="898" height="432" alt="image" src="https://github.com/user-attachments/assets/ce96f1c7-a11a-4b38-bbc2-af1cacce383e" />

## Result
Linux commands are executed in the linux terminal successfully.

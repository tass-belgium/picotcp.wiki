The **pico_frame** structure is the most important structure in the stack. It acts like a container for buffers of data, and it has been designed to work minimizing the duplication of the actual buffer, while still being accessible from all the layers. There are many members in this structure, but the most important are:
 * **buffer**
 * **buffer_len**
 * **start**
 * **len**
 * **usage_count**
 * **\*_hdr** (internal pointers) / **\*_len**
 * **notify_free**
 * **next**

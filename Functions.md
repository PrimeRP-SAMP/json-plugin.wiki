**Description:** Parses JSON buffer

**Parameter(s):**
* _buffer_ — Buffer to parse
* _node_ — Output node

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_PARSER_ERR on parser error
* JSON_CALL_NODE_NOT_EXISTS_ERR if no output node was provided
  ```pawn
  native JsonCallResult:JSON_Parse(const buf[], &JsonNode:node);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_Parse("{\"key1\":1,\"key2\":2,\"key3\":3}", node);
  ```

***

**Description:** Parses JSON file

**Parameter(s):**
* _filename_ — Name of file to parse
* _node_ — Output node

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_PARSER_ERR on parser error
* JSON_CALL_NODE_NOT_EXISTS_ERR if no output node was provided
* JSON_CALL_NO_SUCH_FILE_ERR if file not exists
  ```pawn
  native JsonCallResult:JSON_ParseFile(const path[], &JsonNode:node);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  ```

***

**Description:** Saves JSON node to file

**Parameter(s):**
* _filename_ — Name of file to save in
* _node_ — Node to save
* _indent_ — Count of spaces for tabulation. Default: -1

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_UNKNOWN_ERR on any exception
* JSON_CALL_NODE_NOT_EXISTS_ERR if no node was provided
* JSON_CALL_NO_SUCH_DIR_ERR if output path (not a file) does not exist
  ```pawn
  native JsonCallResult:JSON_SaveFile(const path[], const JsonNode:node, indent = -1);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_Parse("{\"key1\":1,\"key2\":2,\"key3\":3}", node);
  JSON_SaveFile("another_dump.json", node, 2);
  ```

***

**Description:** Converts JSON Node to string

**Parameter(s):**
* _node_ — Node to convert
* _out_ — Output buffer
* _out_size_ — Output buffer size
* _indent_ — Count of spaces for tabulation. Default: -1

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_PARSER_ERR on parser error
* JSON_CALL_NODE_NOT_EXISTS_ERR if no output node was provided
  ```pawn
  native JsonCallResult:JSON_Stringify(const JsonNode:node, buf[], len = sizeof(buf), indent = -1);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);

  new buffer[256];
  JSON_Stringify(node, buffer);
  printf("%s", buffer);

  // Or:
  new buffer[256];
  JSON_Stringify(node, buffer, 256, 2);
  printf("%s", buffer);
  ```

***

**Description:** Prints JsonNode to console

**Parameter(s):**
* _node_ — Node to dump

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not specified
  ```pawn
  native JsonCallResult:JSON_Dump(const JsonNode:node);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_Parse("{\"key1\":1,\"key2\":2,\"key3\":3}", node);
  JSON_Dump(node);
  ```

***

**Description:** Returns node type

**Parameter(s):**
* _node_ — Node to check type of

**Returns:**
* JsonNodeType on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided
  ```pawn
  native JsonNodeType:JSON_NodeType(const JsonNode:node);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  if (JSON_GetNodeType(node) == JSON_NODE_INT) {
    print("This is integer!");
  }
  ```

***

**Description:** Constructs null node

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Null();
  ```

**Example:**
  ```pawn
  new JsonNode:node = JSON_Array(
    JSON_Null(),
    JSON_Bool(true),
    JSON_Int(8),
    JSON_Float(8.5),
    JSON_String("hello"),
    JSON_Object(
      "nickname", JSON_String("Katsuro_Kobayashi"),
      "score", JSON_Int(32),
      "fraction", JSON_String("SFPD")
    )
  );
  ```

***

**Description:** Constructs boolean node

**Parameter(s):**
* _value_ — Value to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Bool(const bool:value);
  ```

**Example:**
  ```pawn
  new JsonNode:node = JSON_Array(
    JSON_Null(),
    JSON_Bool(true),
    JSON_Int(8),
    JSON_Float(8.5),
    JSON_String("hello"),
    JSON_Object(
      "nickname", JSON_String("Katsuro_Kobayashi"),
      "score", JSON_Int(32),
      "fraction", JSON_String("SFPD")
    )
  );
  ```

***

**Description:** Constructs int node

**Parameter(s):**
* _value_ — Value to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Int(const value);
  ```

**Example:**
  ```pawn
  new JsonNode:node = JSON_Array(
    JSON_Null(),
    JSON_Bool(true),
    JSON_Int(8),
    JSON_Float(8.5),
    JSON_String("hello"),
    JSON_Object(
      "nickname", JSON_String("Katsuro_Kobayashi"),
      "score", JSON_Int(32),
      "fraction", JSON_String("SFPD")
    )
  );
  ```

***

**Description:** Constructs float node

**Parameter(s):**
* _value_ — Value to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Float(const Float:value);
  ```

**Example:**
  ```pawn
  new JsonNode:node = JSON_Array(
    JSON_Null(),
    JSON_Bool(true),
    JSON_Int(8),
    JSON_Float(8.5),
    JSON_String("hello"),
    JSON_Object(
      "nickname", JSON_String("Katsuro_Kobayashi"),
      "score", JSON_Int(32),
      "fraction", JSON_String("SFPD")
    )
  );
  ```

***

**Description:** Contructs string node

**Parameter(s):**
* _value_ — Value to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_String(const value[]);
  ```

**Example:**
  ```pawn
  new JsonNode:node = JSON_Array(
    JSON_Null(),
    JSON_Bool(true),
    JSON_Int(8),
    JSON_Float(8.5),
    JSON_String("hello"),
    JSON_Object(
      "nickname", JSON_String("Katsuro_Kobayashi"),
      "score", JSON_Int(32),
      "fraction", JSON_String("SFPD")
    )
  );
  ```

***

**Description:** Contructs object node

**Parameter(s):**
* _params_ — List of <key, JsonNode> to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Object({_, JsonNode}:...);
  ```

**Example:**
  ```pawn
  new JsonNode:node = JSON_Array(
    JSON_Null(),
    JSON_Bool(true),
    JSON_Int(8),
    JSON_Float(8.5),
    JSON_String("hello"),
    JSON_Object(
      "nickname", JSON_String("Katsuro_Kobayashi"),
      "score", JSON_Int(32),
      "fraction", JSON_String("SFPD")
    )
  );
  ```

***

**Description:** Contructs array node

**Parameter(s):**
* _params_ — List of JsonNode to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Array(JsonNode:...);
  ```

**Example:**
  ```pawn
  new JsonNode:node = JSON_Array(
    JSON_Null(),
    JSON_Bool(true),
    JSON_Int(8),
    JSON_Float(8.5),
    JSON_String("hello"),
    JSON_Object(
      "nickname", JSON_String("Katsuro_Kobayashi"),
      "score", JSON_Int(32),
      "fraction", JSON_String("SFPD")
    )
  );
  ```

***

**Description:** Appends second_node to first_node

**Parameter(s):**
* _first_node_ — Parent node
* _second_node_ — Node to add

**Returns:**
* JsonNode on success
* JSON_CALL_WRONG_TYPE_ERR if type of first node is not the same one or if their type is not an array or object
* JSON_CALL_NODE_NOT_EXISTS_ERR if first or second node was not provided
  ```pawn
  native JsonNode:JSON_Append(const JsonNode:first_node, const JsonNode:second_node);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  new JsonNode:node2;
  JSON_ParseFile("dump2.json", node2);
  new JsonNode:appended = JSON_Append(node, node2);
  ```

***

**Description:** Sets null to JsonNode[key]

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if no node was provided
  ```pawn
  native JsonCallResult:JSON_SetNull(JsonNode:node, const key[]);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  JSON_SetNull(node, "key");
  ```

***

**Description:** Sets boolean to JsonNode[key]

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _value_ — Value to set

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if no node was provided
  ```pawn
  native JsonCallResult:JSON_SetBool(JsonNode:node, const key[], const bool:value);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  JSON_SetBool(node, "key", true);
  ```

***

**Description:** Sets integer to JsonNode[key]

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _value_ — Value to set

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if no node was provided
  ```pawn
  native JsonCallResult:JSON_SetInt(JsonNode:node, const key[], const value);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  JSON_SetInt(node, "key", 5);
  ```

***

**Description:** Sets float to JsonNode[key]

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _value_ — Value to set

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if no node was provided
  ```pawn
  native JsonCallResult:JSON_SetFloat(JsonNode:node, const key[], const Float:value);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  JSON_SetFloat(node, "key", 5.8);
  ```

***

**Description:** Sets string to JsonNode[key]

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _value_ — Value to set

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if no node was provided
  ```pawn
  native JsonCallResult:JSON_SetString(JsonNode:node, const key[], const value[]);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  JSON_SetString(node, "key", "Elon_Musk");
  ```

***

**Description:** Sets object to JsonNode[key]

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _value_node_ — Node to set

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if first/second node was not provided
  ```pawn
  native JsonCallResult:JSON_SetObject(JsonNode:node, const key[], const JsonNode:value);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  JSON_SetObject(node, "key", JSON_Object("obj_key", JSON_Int(58)));
  ```

***

**Description:** Sets array to JsonNode[key]

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _value_node_ — Node to set

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if first/second node was not provided
  ```pawn
  native JsonCallResult:JSON_SetArray(JsonNode:node, const key[], const JsonNode:value);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  JSON_SetArray(node, "key", JSON_Array(JSON_Int(58), JSON_String("hello")));
  ```

***

**Description:** Gets boolean value of JsonNode within JsonNode by key

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _out_ — Output value

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key
  ```pawn
  native JsonCallResult:JSON_GetBool(const JsonNode:node, const key[], &bool:output);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  new bool:my_bool;
  JSON_ParseFile("dump.json", node);
  JSON_GetBool(node, "key", my_bool);
  ```

***

**Description:** Gets integer value of JsonNode within JsonNode by key

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _out_ — Output value

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key
  ```pawn
  native JsonCallResult:JSON_GetInt(const JsonNode:node, const key[], &output);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  new my_int;
  JSON_ParseFile("dump.json", node);
  JSON_GetInt(node, "key", my_int);
  ```

***

**Description:** Gets float value of JsonNode within JsonNode by key

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _out_ — Output value

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key
  ```pawn
  native JsonCallResult:JSON_GetFloat(const JsonNode:node, const key[], &Float:output);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  new Float:my_float;
  JSON_ParseFile("dump.json", node);
  JSON_GetFloat(node, "key", my_float);
  ```

***

**Description:** Gets string value of JsonNode within JsonNode by key

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _out_ — Output buffer
* _out_size_ — Output buffer size

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key
  ```pawn
  native JsonCallResult:JSON_GetString(const JsonNode:node, const key[], output[], len = sizeof(output));
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  new my_str[256];
  JSON_ParseFile("dump.json", node);
  JSON_GetString(node, "key", my_str);
  ```

***

**Description:** Gets value of JsonNode within JsonNode by key

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _out_ — Output value

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key
  ```pawn
  native JsonCallResult:JSON_GetObject(const JsonNode:node, const key[], &JsonNode:output);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  new JsonNode:my_obj;
  JSON_ParseFile("dump.json", node);
  JSON_GetObject(node, "key", my_obj);
  ```

***

**Description:** Gets value of JsonNode within JsonNode by key

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object
* _out_ — Output value

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key
  ```pawn
  native JsonCallResult:JSON_GetArray(const JsonNode:node, const key[], &JsonNode:output);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  new JsonNode:my_arr;
  JSON_ParseFile("dump.json", node);
  JSON_GetArray(node, "key", my_arr);
  ```

***

**Description:** Gets type of JsonNode from object by provided key

**Parameter(s):**
* _node_ — Parent node
* _key_ — Key of JsonNode in object

**Returns:**
* JsonNodeType on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key
  ```pawn
  native JsonNodeType:JSON_GetType(const JsonNode:node, const key[]);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  if (JSON_GetType(node, "some_Float") == JSON_NODE_FLOAT) {
    print("This is a float!");
  }
  ```

***

**Description:** Gets size of JsonNode

**Parameter(s):**
* _node_ — Node to get size of
* _out_ — Output value

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key
  ```pawn
  native JsonCallResult:JSON_ArrayLength(const JsonNode:node, &length);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  new size;
  JSON_ArrayLength(node, size);
  printf("Array len is: %d", size)
  ```

***

**Description:** Returns native JsonNode from JSON array by index. Native JsonNode value can be accessed by various functions

**Parameter(s):**
* _node_ — Parent node
* _index_ — Index of item within array
* _out_ — Output JsonNode

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_WRONG_TYPE_ERR if parent node is not an array
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided index
  ```pawn
  native JsonCallResult:JSON_ArrayObject(const JsonNode:node, index, &JsonNode:output);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  new JsonNode:native_node;
  JSON_ArrayObject(node, 12, native_node);
  new int_val;
  JSON_GetNodeInt(native_node, int_val);
  printf("Node value is: %d", int_val);
  ```

***

**Description:** Iterates an array and pushes next item index and current item into out

**Parameter(s):**
* _node_ — An array to iterate
* _index_ — Index of next item
* _out_ — Output JsonNode

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_WRONG_TYPE_ERR if parent node is not an array
* JSON_CALL_NODE_NOT_EXISTS_ERR if there is no any item within array anymore
  ```pawn
  native JsonCallResult:JSON_ArrayIterate(const JsonNode:node, &index, &JsonNode:output);
  ```

**Example:**
  ```pawn
  new JsonNode:casino, index = 0, data[CASINO_DATA], casinoid;
  while(!JSON_ArrayIterate(motels, index, motel))
  {
    JSON_GetInt(casino, "casinoId", casinoid);
    JSON_GetString(casino, "name", data[CasinoName]);
    JSON_GetFloat(casino, "x", data[CasinoX]);
    JSON_GetFloat(casino, "y", data[CasinoY]);
    JSON_GetFloat(casino, "z", data[CasinoZ]);
    JSON_GetInt(casino, "interior", data[CasinoInterior]);
    JSON_GetInt(casino, "world", data[CasinoVirtualWorld]);
    map_add_arr(casinosList, casinoid, data);
  }
  ```

***

**Description:** Appends any given JsonNode to an existing JsonNode array within parent node

**Parameter(s):**
* _node_ — Parent array to add to (object)
* _key_ — Key of subnode to add in (array)
* _value_node_ — Node to add

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_WRONG_TYPE_ERR if parent node is not an object or subnode is not an array
* JSON_CALL_NODE_NOT_EXISTS_ERR if there is no any item within array anymore
  ```pawn
  native JsonCallResult:JSON_ArrayAppend(JsonNode:node, const key[], const JsonNode:input);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  new JsonNode:node2;
  JSON_ParseFile("dump2.json", node2);
  JSON_ArrayAppend(node, "some_arr", node2);
  ```

***

**Description:** Removes item(s) from array within parent node if they equal to value_node

**Parameter(s):**
* _node_ — Parent node (object)
* _key_ — Key of array within parent object
* _value_node_ — Similar node to compare by

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_WRONG_TYPE_ERR if parent node or subnode is not an array
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key
  ```pawn
  native JsonCallResult:JSON_ArrayRemove(JsonNode:node, const key[], const JsonNode:input);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  new JsonNode:node2;
  JSON_ParseFile("dump2.json", node2);
  JSON_ArrayRemove(node, "some_arr", node2);
  ```

***

**Description:** Removes item from array by specified key within parent node by index

**Parameter(s):**
* _node_ — Parent node (object)
* _key_ — Key of array within parent object
* _index_ — Index of item within array

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_WRONG_TYPE_ERR if parent node or subnode is not an array
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key/index
* JSON_CALL_UNKNOWN_ERR on any unhandled exception
  ```pawn
  native JsonCallResult:JSON_ArrayRemoveIndex(JsonNode:node, const key[], const index);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  JSON_ArrayRemoveIndex(node, "some_arr", 12);
  ```

***

**Description:** Clears an array within parent object by specified key

**Parameter(s):**
* _node_ — Parent node (object)
* _key_ — Key of array within parent object

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_WRONG_TYPE_ERR if parent node or subnode is not an array
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key/index
  ```pawn
  native JsonCallResult:JSON_ArrayClear(JsonNode:node, const key[]);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  JSON_ArrayClear(node, "some_arr");
  ```

***

**Description:** Removes an item from object by specified key

**Parameter(s):**
* _node_ — Parent node (object)
* _key_ — Key of item within object

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_WRONG_TYPE_ERR if parent node or subnode is not an array
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided or there is no node by provided key/index
  ```pawn
  native JsonCallResult:JSON_Remove(JsonNode:node, const key[]);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  JSON_Remove(node, "some_value");
  ```

***

**Description:** Gets a boolean value of native JsonNode

**Parameter(s):**
* _node_ — Node
* _out_ — Output value

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_WRONG_TYPE_ERR if parent node or subnode is not an array
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided
  ```pawn
  native JsonCallResult:JSON_GetNodeBool(const JsonNode:node, &bool:output);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  new JsonNode:native_node;
  JSON_ArrayObject(node, 12, native_node);
  new bool:bool_val;
  JSON_GetNodeBool(native_node, bool_val);
  printf("Node value is: %d", bool_val);
  ```

***

**Description:** Gets a integer value of native JsonNode

**Parameter(s):**
* _node_ — Node
* _out_ — Output value

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_WRONG_TYPE_ERR if parent node or subnode is not an array
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided
  ```pawn
  native JsonCallResult:JSON_GetNodeInt(const JsonNode:node, &output);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  new JsonNode:native_node;
  JSON_ArrayObject(node, 12, native_node);
  new int_val;
  JSON_GetNodeInt(native_node, int_val);
  printf("Node value is: %d", int_val);
  ```

***

**Description:** Gets a float value of native JsonNode

**Parameter(s):**
* _node_ — Node
* _out_ — Output value

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_WRONG_TYPE_ERR if parent node or subnode is not an array
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided
  ```pawn
  native JsonCallResult:JSON_GetNodeFloat(const JsonNode:node, &Float:output);
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  new JsonNode:native_node;
  JSON_ArrayObject(node, 12, native_node);
  new Float:float_val;
  JSON_GetNodeFloat(native_node, bool_val);
  printf("Node value is: %f", float_val);
  ```

***

**Description:** Gets a string value of native JsonNode

**Parameter(s):**
* _node_ — Node
* _out_ — Output buffer
* _out_size_ — Size of output buffer

**Returns:**
* JSON_CALL_NO_ERR on success
* JSON_CALL_WRONG_TYPE_ERR if parent node or subnode is not an array
* JSON_CALL_NODE_NOT_EXISTS_ERR if node was not provided
  ```pawn
  native JsonCallResult:JSON_GetNodeString(const JsonNode:node, output[], len = sizeof(output));
  ```

**Example:**
  ```pawn
  new JsonNode:node;
  JSON_ParseFile("dump.json", node);
  new JsonNode:native_node;
  JSON_ArrayObject(node, 12, native_node);
  new str_val[256];
  JSON_GetNodeString(native_node, str_val);
  printf("Node value is: %s", str_val);
  ```
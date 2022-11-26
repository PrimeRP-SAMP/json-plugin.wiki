# Functions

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


***

**Description:** Constructs null node

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Null();
  ```


***

**Description:** Constructs boolean node

**Parameter(s):**
* _value_ — Value to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Bool(const bool:value);
  ```


***

**Description:** Constructs int node

**Parameter(s):**
* _value_ — Value to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Int(const value);
  ```


***

**Description:** Constructs float node

**Parameter(s):**
* _value_ — Value to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Float(const Float:value);
  ```


***

**Description:** Contructs string node

**Parameter(s):**
* _value_ — Value to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_String(const value[]);
  ```


***

**Description:** Contructs object node

**Parameter(s):**
* _params_ — List of <key, JsonNode> to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Object({_, JsonNode}:...);
  ```


***

**Description:** Contructs array node

**Parameter(s):**
* _params_ — List of JsonNode to set

**Returns:** JsonNode
  ```pawn
  native JsonNode:JSON_Array(JsonNode:...);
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


***

**Description:** Sets boolean to JsonNode[key]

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


***

**Description:** Sets boolean to JsonNode[key]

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


***

**Description:** Appends any given JsonNode to an existing JsonNode array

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

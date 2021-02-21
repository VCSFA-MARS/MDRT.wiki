This feature allows graph configurations to be generalized for any operation by linking to information from the data set's metadata. When you save a graph configuration that uses auto text tagging, it can be used in automatic report generation and will automatically update the title string to reflect the data set from which it was generated.

# Valid Tags

<operation>
<procedure>
<vehicle>

| Tag           | Behavior |
| ------        | ------ |
| `<operation>` | Inserts the contents of the operation-name - most commonly used |
| `<procedure>` | Inserts a procedure name, as saved in meta data. |
| `<vehicle>`   | Inserts the text "Vehicle Support" if the metadata `vehicle support` is true |

## Example

Let's look at the behavior of this title string for different metadata

> `<operation> LO2 Flow Control <procedure> <vehicle>`

With the following metadata:

| MetaData Tag   | Value        |
| -------------- | ------------ |
|operation-name  | NC-1234 OP-20|
|procedure       |              |
|vehicle-support | FALSE        |

Result: `NC-1234 OP-20 LO2 Flow Control`

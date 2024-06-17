DropdownButton<String>(
  value: selectedValue, // Currently selected value
  items: ['One', 'Two', 'Three'].map((String value) { // List of items
    return DropdownMenuItem<String>(
      value: value, // Value for each item
      child: Text(value), // Display text for each item
    );
  }).toList(),
  onChanged: (String? newValue) { // Called when an item is selected
    setState(() {
      selectedValue = newValue; // Update the selected value
    });
  },
  hint: Text('Select an item'), // Hint text when no item is selected
  disabledHint: Text('Dropdown is disabled'), // Hint text when dropdown is disabled
  icon: Icon(Icons.arrow_downward), // Custom dropdown icon
  iconDisabledColor: Colors.grey, // Color of icon when disabled
  iconEnabledColor: Colors.blue, // Color of icon when enabled
  iconSize: 24.0, // Size of the dropdown icon
  underline: Container( // Custom underline
    height: 2,
    color: Colors.deepPurpleAccent,
  ),
  style: TextStyle( // Custom text style
    color: Colors.black,
    fontSize: 16,
  ),
  isDense: true, // Reduce vertical padding
  isExpanded: true, // Expand to fill parent width
  dropdownColor: Colors.amber, // Background color of dropdown menu
  elevation: 8, // Elevation of dropdown menu
  focusColor: Colors.red, // Focus color
  focusNode: FocusNode(), // Focus node
  autofocus: true, // Autofocus
);

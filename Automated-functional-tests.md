Sahi - Web Automation and Test Tool. Sahi helps automate testing of complex web applications.

You need: Sahi - http://sourceforge.net/projects/sahi/

The script contents looks like this (probably not updated to work with the most recent version): 
<code>
// Go to index
_navigateTo("http://127.0.0.1:8080/testmaven-maven/index.html");

// Add document to the DB
_click(_submit("Add random document to database"));

var $expectedadd = "Successfully added document to database."; // Expected string for success

var $messageadd  = _getText(_div("message"));                  // Untrimmed contents of the div containing the response

var $idadd       = $messageadd.slice(45);                      // Trimmed above string to only get the id of the added db element

var $actualadd   = $messageadd.slice(0, 40);                   // Trimmed aboveabove string to only get the text related to success/failure

// Is the expected (success) text equal to the (trimmed) response text?
_assertEqual($actualadd, $expectedadd);

// Go back to index
_click(_submit("Back to index"));

// Try to delete the document we just added
_setValue(_textbox("id"), $idadd);
_click(_submit("Remove document from database"));

// We will append the id to this text to check against the entire contents of the response
var $expecteddel = "Successfully deleted document. ID: "; 

// Response
var $messagedel  = _getText(_div("message"));

_assertEqual($messagedel, $expecteddel + $idadd);
_click(_submit("Back to index"));
</code>
## Approach#1: New Exception class with @ResponseStatus
1. Create an exception class extending from RuntimeException
2. Annotate with @ResponseStatus(code = HttpStatus.NOT_FOUND)
3. Throw the Exception.

@ResponseStatus(code = HttpStatus.NOT_FOUND)

public class ResourceNotFoundException extends EntityNotFoundException {

	public ResourceNotFoundException(String message) {

		super(message);

	}
}


## Approach#2: Handling specific one custom exception .
Write an Exception Handling method and Annotated with @ExceptionHandler(<Custom>Exception.class) in Controller class
Example: 
@ExceptionHandler(ResourceNotFoundException.class) 

	public ResponseEntity<ErrorDetails> handleResourceNotFoundException(WebRequest request,ResourceNotFoundException exception){

		ErrorDetails details = new ErrorDetails(
				LocalDateTime.now(),
				exception.getMessage(),
				request.getDescription(false),
				"ITEM_NOT_FOUND"
				);

		ResponseEntity<ErrorDetails> re= new ResponseEntity<ErrorDetails>(details, HttpStatus.NOT_FOUND);
		return re;

## Approach#3: Handling all specific exceptions and global expectations in at single place.

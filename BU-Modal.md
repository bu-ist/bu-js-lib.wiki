# BU Modal 

**Authors:** Brendan Gannon, Mark Slade

This is a jQuery library written for use in WordPress.  It is part of the BU JS Library plugin, meaning you can add it to your page by just referring to its handle:

    wp_enqueue_script('bu-modal');
    wp_enqueue_style('bu-modal');

## Usage

There are a few ways to use `BuModal`, depending on how hands-on you want to be.

### Automatic

For the typical case where you have an element (`#some-popup`) that you want to display in a modal when a button (`#some-btn`) is clicked, this can be all be done pretty simple:

    var modal = new BuModal({
        'el': document.getElementById("some-popup"),
        'buttons': document.getElementById("some-btn")
    });

This creates a modal that's all ready  to go, and  you likely won't need to manipulate the `modal` object again. As the name suggests, buttons can be multiple elements, such as ".help" links.

### Manual

The manual method is when you create a modal object, and use your own logic to open it on demand.

    var modal = new BuModal({
        "el": document.getElementById("the_contents")
    });
    $("#some-btn").click(function() {
        modal.open(); return false;
    });

### Options

| Option          | Required | Description                                                                                                                                                                                                                                                                                                                                                                                                                                     | 
|-----------------|----------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------| 
| `beforeOpen`    | Optional | Callback function that triggers before a modal is about to open.                                                                                                                                                                                                                                                                                                                                                                                | 
| `afterOpen`     | Optional | Callback function that triggers after a modal just opened.                                                                                                                                                                                                                                                                                                                                                                                      | 
| `beforeLoad`    | Optional | Callback function that triggers before loading asynchronous content via `content_url`. This                                                                                                                                                                                                                                                                                                                                                     | 
| `afterLoad`     | Optional | Callback function that triggers before loading asynchronous content via `content_url`.                                                                                                                                                                                                                                                                                                                                                          | 
| `beforeClose`   | Optional | Callback function that triggers before a modal is about to close.                                                                                                                                                                                                                                                                                                                                                                               | 
| `afterClose`    | Optional | Callback function that triggers after a modal just closed.                                                                                                                                                                                                                                                                                                                                                                                      | 
| `el`            | Optional | The element to display inside the modal.  This will be wrapped in a `bu_modal` class.  If nothing is provided an empty div is used, which could then be populated inside an afterOpen handler.                                                                                                                                                                                                                                                  | 
| `content_url`   | Optional | If provided, el will be populated with content from `content_url`, loaded asynchronously.  `BuModal` will add a `loading-content` class to the modal until loading is complete.  Any content already in `el` is replaced, so it's not generally useful to provide both `el` and `content_url`.  The URL must respond with a `Content-Type` of `text/html` for the response to be treated as such.  Anything else will be treated as plain text. | 
| `buttons`       | Optional | Each element will be set up to open this modal when clicked.                                                                                                                                                                                                                                                                                                                                                                                    | 
| `width, height` | Optional | This allows you to specify inline the dimensions you want for your element.  The same can be accomplished by giving `el` these dimensions ahead of time (via styles, etc), and thus is mostly useful when `el` is omitted, such as when using `content_url`.  If omitted, the dimensions of the modal will default to what is required to fit `el`.                                                                                             | 


### API

| Function          | Description                                                                                                        | 
|-------------------|--------------------------------------------------------------------------------------------------------------------| 
| `modal.open()`    | Display the modal.                                                                                                 | 
| `modal.close()`   | Close the modal.                                                                                                   | 
| `BuModal.close()` | Closes whatever modal happens to be active (`BuModal.active_modal`).  Does nothing if no modal is being displayed. | 


### Styling

The element you provide in the el option will be wrapped in a `bu_modal` class.  When it's visible, it will also gain the `active` class.  The wrapper has no visible elements, although a header bar is inserted before your content element.  This means your element should most likely have a background color and padding. **Planned changes** BU Modal is currently undergoing improvements, with the following planned changes:

*   Still better default styling (positioning logic seems a little quirky).
*   Better handling of hidden elements
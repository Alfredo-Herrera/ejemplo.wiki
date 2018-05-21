# Text Component

_we manipulate the **TEXT** tag and its parameters_

``` [JavaScript]
const Text = (props) => {
    const TEXT = props.headingType.toLowerCase();
    return (
        <TEXT className={props.className}>{props.children}</TEXT>
    );
};
```
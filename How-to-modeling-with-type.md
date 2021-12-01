# modeling patterns with type in a Domain Model

Look at some of the patterns of a typical domain.

* Simple values: This values are represented by primitive types such as strings and integers. But it actually re-defines specific type name, customerId or orderId, ... and so on.
* Combinations of values with AND: This values are groups of closely linked data. It is represented by tuple and record.
* Choices with OR. This values are that selects only one of multiple candidates. It is represented by Algebraic data type.

## Simple values

We define the case name(CustomerId) as a constructor function.
```
utop # type customer_id = CustomerId of int ;;
type customer_id = CustomerId of int
```

We can create customer ID by using the case name(CustomerId).
```
utop # let c = CustomerId 1 ;;
val c : customerId = CustomerId 1
```

We are also able to deconstruct or unwrap a single case union by using pattern match.
```
utop # let (CustomerId v) = c ;;
val v : int = 1
```

## Combinations of values with AND

We can define AND relationship by using record.
```
utop # type customer = {
  customer_id : customer_id;
  customer_info : customer_info;
};;
type customer = { customer_id : customer_id; customer_info : customer_info; }
```

## Choice with OR.

```
utop # type customer_valid_email = CustomerValidEmail of string ;;
type customer_valid_email = CustomerValidEmail of string

utop # type sutomer_invalid_email = CustomerInvalidEmail of string ;;
type sutomer_invalid_email = CustomerInvalidEmail of string

utop # type cusotmer_email = 
  | CustomerValidEmail
  | CustomerInvalidEmail ;;
type cusotmer_email = CustomerValidEmail | CustomerInvalidEmail
```

## Modeling workflows

Some workflows might have multiple inputs and outputs.
In this case, we just create a new type, which use multiple inputs or outputs.

```
type workflow_input =
  | Input1
  | Input2 ;;

type workflow_output =
  | Output1
  | Output2 ;;
```
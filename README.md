# Individual Assignment III : PL/SQL Records, Collections and GOTO Statements Demonstration

**Name** : Vanessa Noelyn
**ID** : 27540
**Course** : Database Development with PL/SQL (INSY 8311)
**Instructor** : Mr Eric Maniraguha

### Assignment Objective :

Demonstrate understanding of PL/SQL Records, Collections and GOTO Statements by solving a realistic problem, implementing them, and documenting results in a professional GitHub repository.

## 1. New Problem statement

A small consultancy needs a quick in-memory checker for **overdue client invoices** so the billing team can prioritise collection calls. Each invoice has an ID, Client Name, Amount, Due Date and a Paid flag. The program should:

* Store multiple invoices in memory using **records and collections**.
* Loop through the collection to display each invoice’s details.
* If an invoice is overdue (Due Date < current date) and not paid, the program should immediately jump to a special handler using a **GOTO** statement to flag it as **"OVERDUE - SEND REMINDER"**.

This keeps the example compact while showing records/collections for in-memory business logic and an explicit GOTO use for urgent cases (overdue invoices).

---

## 2. Demonstration (step-by-step)

1. **Define a Record Type**

```sql
-- each invoice record groups invoice-related fields
TYPE invoice_rec IS RECORD (
  invoice_id   NUMBER,
  client_name  VARCHAR2(100),
  amount       NUMBER(12,2),
  due_date     DATE,
  paid         BOOLEAN
);
```

*Fields explained*: `invoice_id` → unique identifier; `client_name` → who owes money; `amount` → invoice total; `due_date` → payment due date; `paid` → TRUE when invoice paid.

2. **Define a Collection Type**

```sql
-- nested table of invoice records
TYPE invoice_table IS TABLE OF invoice_rec;
invoices invoice_table := invoice_table();
```

`invoice_table` is an in-memory collection of `invoice_rec` and `invoices` will hold sample entries.

3. **Add Sample Data**

```sql
-- create space for 5 invoices
invoices.EXTEND(5);

-- invoice 1: current, unpaid
invoices(1).invoice_id := 2001;
invoices(1).client_name := 'Acme Corp';
invoices(1).amount := 1250.00;
invoices(1).due_date := TO_DATE('2025-11-20','YYYY-MM-DD');
invoices(1).paid := FALSE;

-- invoice 2: overdue and unpaid -> should trigger GOTO
invoices(2).invoice_id := 2002;
invoices(2).client_name := 'BlueMountain Ltd';
invoices(2).amount := 560.50;
invoices(2).due_date := TO_DATE('2025-10-15','YYYY-MM-DD');
invoices(2).paid := FALSE;

-- invoice 3: paid already
invoices(3).invoice_id := 2003;
invoices(3).client_name := 'Crest Innovations';
invoices(3).amount := 300.00;
invoices(3).due_date := TO_DATE('2025-11-05','YYYY-MM-DD');
invoices(3).paid := TRUE;

-- invoice 4: due today (not overdue)
invoices(4).invoice_id := 2004;
invoices(4).client_name := 'Delta Partners';
invoices(4).amount := 789.99;
invoices(4).due_date := TRUNC(SYSDATE);
invoices(4).paid := FALSE;

-- invoice 5: long-overdue and unpaid -> should trigger GOTO
invoices(5).invoice_id := 2005;
invoices(5).client_name := 'Evergreen LLC';
invoices(5).amount := 4020.75;
invoices(5).due_date := TO_DATE('2025-08-01','YYYY-MM-DD');
invoices(5).paid := FALSE;
```

> Note: The sample dates are anchored to the environment date (Nov 11, 2025). If you run this later, update the dates so at least one invoice remains overdue to demonstrate the GOTO handler.

4. **Process the Collection and handle overdues**

```sql
DECLARE
  -- record and collection types (as shown above) would be declared here
  TYPE invoice_rec IS RECORD (
    invoice_id   NUMBER,
    client_name  VARCHAR2(100),
    amount       NUMBER(12,2),
    due_date     DATE,
    paid         BOOLEAN
  );

  TYPE invoice_table IS TABLE OF invoice_rec;
  invoices invoice_table := invoice_table();

BEGIN
  -- sample data (same as step 3)
  invoices.EXTEND(5);
  invoices(1).invoice_id := 2001; invoices(1).client_name := 'Acme Corp'; invoices(1).amount := 1250.00; invoices(1).due_date := TO_DATE('2025-11-20','YYYY-MM-DD'); invoices(1).paid := FALSE;
  invoices(2).invoice_id := 2002; invoices(2).client_name := 'BlueMountain Ltd'; invoices(2).amount := 560.50; invoices(2).due_date := TO_DATE('2025-10-15','YYYY-MM-DD'); invoices(2).paid := FALSE;
  invoices(3).invoice_id := 2003; invoices(3).client_name := 'Crest Innovations'; invoices(3).amount := 300.00; invoices(3).due_date := TO_DATE('2025-11-05','YYYY-MM-DD'); invoices(3).paid := TRUE;
  invoices(4).invoice_id := 2004; invoices(4).client_name := 'Delta Partners'; invoices(4).amount := 789.99; invoices(4).due_date := TRUNC(SYSDATE); invoices(4).paid := FALSE;
  invoices(5).invoice_id := 2005; invoices(5).client_name := 'Evergreen LLC'; invoices(5).amount := 4020.75; invoices(5).due_date := TO_DATE('2025-08-01','YYYY-MM-DD'); invoices(5).paid := FALSE;

  FOR i IN 1..invoices.COUNT LOOP
    -- check if invoice is overdue and not paid
    IF (invoices(i).due_date < TRUNC(SYSDATE)) AND (NOT invoices(i).paid) THEN
      GOTO OVERDUE_HANDLER; -- jump to the label that handles overdues
    END IF;

    -- normal display for non-overdue invoices
    DBMS_OUTPUT.PUT_LINE('Invoice ID: ' || invoices(i).invoice_id || ' | Client: ' || invoices(i).client_name || ' | Amount: ' || TO_CHAR(invoices(i).amount,'FM9999990.00') || ' | Due: ' || TO_CHAR(invoices(i).due_date,'YYYY-MM-DD') || ' | Paid: ' || CASE WHEN invoices(i).paid THEN 'YES' ELSE 'NO' END);
    CONTINUE;

    <<OVERDUE_HANDLER>>
    DBMS_OUTPUT.PUT_LINE('*** OVERDUE - SEND REMINDER --> Invoice ID: ' || invoices(i).invoice_id || ' | Client: ' || invoices(i).client_name || ' | Amount: ' || TO_CHAR(invoices(i).amount,'FM9999990.00') || ' | Due: ' || TO_CHAR(invoices(i).due_date,'YYYY-MM-DD'));
    -- you could add follow-up actions here (e.g., increment reminder counter, create task)
  END LOOP;

END;
/
```

**How it works**:

* `FOR i IN 1..invoices.COUNT LOOP` iterates each invoice record.
* The `IF` checks whether the invoice `due_date` is earlier than today and `paid` is FALSE. If so, the `GOTO OVERDUE_HANDLER` immediately transfers control to the labeled block `<<OVERDUE_HANDLER>>`.
* `DBMS_OUTPUT.PUT_LINE` prints invoice details. `CONTINUE` ensures the loop proceeds cleanly.

---

## 3. Implementation Notes

* When running in SQL*Plus or SQL Developer enable server output: `SET SERVEROUTPUT ON`.
* The `BOOLEAN` type is PL/SQL-only; if you want to store the sample data in a real table, use a `CHAR(1)` or `NUMBER(1)` flag instead.
* The `GOTO` statement is shown here for pedagogy — prefer clearer control structures in production code.

## 4. Conclusion

### Key Concepts Demonstrated

* **Record**: Groups invoice details into a single variable.
* **Collection**: Holds multiple invoice records in memory for easy iteration.
* **GOTO**: Provides explicit control flow to immediately handle exceptional cases (overdue invoices) without nested conditionals.

---

*End of document.*

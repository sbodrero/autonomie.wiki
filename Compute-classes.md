
# TaskCompute:

## att:
* Should have a total_ht and a tva method
* line_groups = ()
* all_lines = ()
* Should have a total_ht and a tva method
* discounts = []
* expenses = 0
* expenses_ht = 0
* expenses_tva = -1
* round_floor = False

## methods:
* floor (1)
* groups_total_ht (1)
* discount_total_ht (1)
* total_ht (4)
* get_tvas (2)
* get_tvas_by_product (2)
* tva_amount (4)
* total_ttc (1)
* total (4)
* expenses_amount (1)
* get_expenses_tva (1)
* get_expense_ht (1)
* no_tva (1)
* add_ht_by_tva (static) (1)
* tva_ht_parts (1)
* tva_ttc_parts (1)

# InvoiceCompute -> hérite TaskCompute

## attr:
* Should have an amount attribute
* payments = []
* cancelinvoice = []

## methods:
* payments_sum (1)
* cancelinvoice_amount (1)
* paid (1)
* topay (1)
* tva_paid_parts (1)
* tva_cancelinvoice_parts
* topay_by_tvas (1)

# EstimationCompute -> hérite TaskCompute

## attr:
* deposit = None
* manualDeliverables = None
* payment_lines = None

## methods:
* get_default_tva (1)
* deposit_amounts (1)
* deposit_amount (1)
* get_nb_payment_lines (1)
* paymentline_amounts (1)
* manual_payment_line_amounts (1)
* deposit_amount_ttc (1)
* paymentline_amount_ttc (1)
* sold (1)

# GroupCompute

## methods:
* get_tvas
* get_tvas_by_product
* tva_amount
* total_ht
* total_ttc

# LineCompute

## attr:
* cost = None
* tva = None
* quantity = 1

## methods:
* total_ht
* tva_amount
* total

# DiscountLineCompute

## attr:
* amount = 0
* tva = 0

## methods:
* total_ht
* tva_amount
* total


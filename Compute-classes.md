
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
* floor
* groups_total_ht
* discount_total_ht
* total_ht
* get_tvas
* get_tvas_by_product
* tva_amount
* total_ttc
* total
* expenses_amount
* get_expenses_tva
* get_expense_ht
* no_tva
* add_ht_by_tva (static)
* tva_ht_parts
* tva_ttc_parts

# InvoiceCompute -> hérite TaskCompute

## attr:
* Should have an amount attribute
* payments = []
* cancelinvoice = []

## methods:
* payments_sum
* cancelinvoice_amount
* paid
* topay
* tva_paid_parts
* tva_cancelinvoice_parts
* topay_by_tvas

# EstimationCompute

## attr:
* deposit = None
* manualDeliverables = None
* payment_lines = None

## methods:
* get_default_tva
* deposit_amounts
* deposit_amount
* get_nb_payment_lines
* paymentline_amounts
* manual_payment_line_amounts
* deposit_amount_ttc
* paymentline_amount_ttc
* sold


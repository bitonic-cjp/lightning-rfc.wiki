# Splice-in/-out / Reanchoring

# Multi-currency support / Atomic Swaps

# Dual funded channels

# Spontaneous Payments

## Paymenthash passed as error
The sender of a spontaneous payment can start a bogus payment asking the recipient to return a `paymenthash`. The recipient generates a payment key and returns its hash as an error, so the sender can now perform a real payment using that hash. The advantage is that we still keep the receipt functionality of the payment key.

# Open Questions
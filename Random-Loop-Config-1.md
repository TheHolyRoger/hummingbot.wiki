`########################################################
###       Random Loop Trade strategy config          ###
########################################################

template_version: 2
strategy: random_loop_trade

# The following configuations are only required for the
# simple trade strategy

# Exchange and token parameters.
# exchange: altmarkets

# Token trading pair for the exchange, e.g. BTC-USDT
market: altmarkets
market_trading_pair_tuple: "ROGER-BTC"

# Type of Order (Limit/Market)
order_type: market

# Size of the Order
order_amount: 4.0
order_amount_min: 1.0
order_amount_max: 10.0

# Specify buy/sell. Set to True for Buy and False for Sell
is_buy: false
ping_pong_enabled: true

# Price of Order (in case of Limit Order)
order_price: 0.00000006
order_price_min: 0.00000001
order_price_max: 0.00000003

# Time in seconds before cancelling the limit order
# If cancel_order wait time is 60 and the order is still open after 60 seconds since placing the order,
# it will cancel the limit order.
cancel_order_wait_time: 10

# How long to wait before placing the order (in seconds)
time_delay: 2

# For more detailed information, see:
# https://docs.hummingbot.io/strategies/simple-trade/#configuration-parameters
`
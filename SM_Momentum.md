## Algorithmic Trading with Momentum Strategy
> This project focuses on Quantitative Finance by implementing a momentum-based trading strategy. Unlike predictive AI models, this system uses historical price action and mathematical indicators to generate objective "Buy" and "Sell" signals, aiming to capitalize on existing market trends.

## Technical Stack
> Data Source: Real-time financial data integration via the yfinance API.
> Libraries: pandas for time-series manipulation and Plotly for high-end, interactive financial charting.
> Strategy Type: Trend Following / Momentum, which assumes that assets moving strongly in one direction will continue that movement for a period.

## Strategy Mechanism
> Indicator Calculation: The system calculates the "Momentum" indicator, typically by measuring the change in closing prices over a specific look-back period.
> Signal Generation:
> Buy Signal: Triggered when the momentum crosses a positive threshold, indicating an upward trend acceleration.
> Sell Signal: Triggered when the momentum turns negative or crosses below a specific level, indicating a trend reversal or weakening.
> Visual Backtesting: The project uses specialized financial charts to overlay these signals onto the price data, allowing for a visual audit of the strategy's historical performance.

## Key Features
> Interactive Visualization: Uses make_subplots to display both the stock price and the momentum oscillator simultaneously.
> Interactive Visualization: Uses make_subplots to display both the stock price and the momentum oscillator simultaneously.
> Data-Driven Logic: Eliminates emotional bias in trading by relying strictly on mathematical crossovers.
> Scalability: The script is designed to be ticker-agnostic, meaning it can be applied to any stock, index, or cryptocurrency supported by Yahoo Finance.
> Data-Driven Logic: Eliminates emotional bias in trading by relying strictly on mathematical crossovers.
> Scalability: The script is designed to be ticker-agnostic, meaning it can be applied to any stock, index, or cryptocurrency supported by Yahoo Finance.

<img width="1868" height="812" alt="image" src="https://github.com/user-attachments/assets/86b17dc7-d168-4cd4-9f6a-081cb7eb3f26" />

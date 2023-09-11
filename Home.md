<!-- This File contains the documentation for the alpha-vantage-go-wrapper -->

# Alpha Vantage Go Wrapper

The Alpha Vantage Go Wrapper provides a simplified interface for interacting with the [Alpha Vantage API](https://www.alphavantage.co/documentation/). With this wrapper, developers can fetch various financial data points seamlessly.

## Table of Contents
1. [Installation](#installation)
2. [Getting Started](#getting-started)
3. [Client Methods](#client-methods)
    - [Crypto](#crypto)
    - [Currency](#currency)
    - [Technical Indicators](#technical-indicators)
    - [Time Series](#time-series)
4. [Models and Structures](#models-and-structures)
    - [Crypto](#crypto)
    - [Currency](#currency)
    - [Technical Indicators](#technical-indicators)
    - [Time Series](#time-series)
5. [Examples](#examples)
6. [Contribution and Support](#contribution-and-support)
7. [License and Acknowledgments](#license-and-acknowledgments)

## Installation

To install the AlphaVantage API Wrapper, use the standard `go get`:

```bash
go get github.com:masonJamesWheeler/alpha-vantage-go-wrapper
```

## Getting Started

Begin by initializing the client with your API key...

```go
package main

import (
	"os"
	"github.com:masonJamesWheeler/alpha-vantage-go-wrapper/client"
	"github.com:masonJamesWheeler/alpha-vantage-go-wrapper/models"
)

func main() {
	apiKey := os.Getenv("API_KEY") // Set your environment variable or define it here
	cli := client.NewClient(apiKey)
}
```

## Client Methods


### Crypto

### Trend Indicators    

#### 1. GetCryptoIntraday

- **Description**: Retrieves intraday cryptocurrency data.
  
- **Input**:
  - `params models.CryptoOHLCParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the cryptocurrency to fetch.
    - `Interval`: Time interval for data points.
    - `Market`: The target market for the cryptocurrency.
    - `DataType`: Expected data type (e.g., JSON, CSV).
    - `OutputSize`: The number of data points to return.

- **Output**:
  - `*models.CryptoSeriesResponse`: A structured representation of the returned data.
  - `error`: Any error that occurred during the request.

#### 2. GetCryptoDaily

- **Description**: Retrieves daily cryptocurrency data.
  
- **Input**:
  - `params models.CryptoOHLCParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the cryptocurrency to fetch.
    - `Interval`: Time interval for data points.
    - `Market`: The target market for the cryptocurrency.
    - `DataType`: Expected data type (e.g., JSON, CSV).
    - `OutputSize`: The number of data points to return.

- **Output**:
  - `*models.CryptoSeriesResponse`: A structured representation of the returned data.
  - `error`: Any error that occurred during the request.

#### 3. GetCryptoWeekly

- **Description**: Retrieves weekly cryptocurrency data.

- **Input**:
  - `params models.CryptoOHLCParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the cryptocurrency to fetch.
    - `Interval`: Time interval for data points.
    - `Market`: The target market for the cryptocurrency.
    - `DataType`: Expected data type (e.g., JSON, CSV).
    - `OutputSize`: The number of data points to return.

- **Output**:
  - `*models.CryptoSeriesResponse`: A structured representation of the returned data.
  - `error`: Any error that occurred during the request.

#### 4. GetCryptoMonthly

- **Description**: Retrieves monthly cryptocurrency data.

- **Input**:
  - `params models.CryptoOHLCParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the cryptocurrency to fetch.
    - `Interval`: Time interval for data points.
    - `Market`: The target market for the cryptocurrency.
    - `DataType`: Expected data type (e.g., JSON, CSV).
    - `OutputSize`: The number of data points to return.

- **Output**:
  - `*models.CryptoSeriesResponse`: A structured representation of the returned data.
  - `error`: Any error that occurred during the request.

#### 5. GetCryptoExchangeRates

- **Description**: Retrieves cryptocurrency exchange rates.

- **Input**:
  - `params models.CryptoExchangeRateParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `FromCurrency`: The base cryptocurrency for the exchange rate.
    - `ToCurrency`: The target cryptocurrency for the exchange rate.

- **Output**:
  - `models.CurrencyExchangeRateResponse`: A structured representation of the exchange rate.
  - `error`: Any error that occurred during the request.


### Currency

#### 1. GetCurrencyExchangeRates

- **Description**: Retrieves currency exchange rates.

- **Input**:
  - `params models.CurrencyExchangeRateParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `FromCurrency`: The base currency for the exchange rate.
    - `ToCurrency`: The target currency for the exchange rate.

- **Output**:
    - `models.CurrencyExchangeRateResponse`: A structured representation of the exchange rate.
    - `error`: Any error that occurred during the request.

### Technical Indicators

#### 1. GetSMA

- **Description**: Retrieves SMA data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the SMA.
    - `SeriesType`: The series type for the SMA.
    - `Month`: The month for the SMA.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the SMA data.
    - `error`: Any error that occurred during the request.

#### 2. GetEMA

- **Description**: Retrieves EMA data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the EMA.
    - `SeriesType`: The series type for the EMA.
    - `Month`: The month for the EMA.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the EMA data.
    - `error`: Any error that occurred during the request.

#### 3. GetWMA

- **Description**: Retrieves WMA data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the WMA.
    - `SeriesType`: The series type for the WMA.
    - `Month`: The month for the WMA.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the WMA data.
    - `error`: Any error that occurred during the request.

#### 4. GetDEMA

- **Description**: Retrieves DEMA data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the DEMA.
    - `SeriesType`: The series type for the DEMA.
    - `Month`: The month for the DEMA.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the DEMA data.
    - `error`: Any error that occurred during the request.

#### 5. GetTEMA

- **Description**: Retrieves TEMA data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the TEMA.
    - `SeriesType`: The series type for the TEMA.
    - `Month`: The month for the TEMA.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the TEMA data.
    - `error`: Any error that occurred during the request.

#### 6. GetTRIMA

- **Description**: Retrieves TRIMA data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the TRIMA.
    - `SeriesType`: The series type for the TRIMA.
    - `Month`: The month for the TRIMA.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the TRIMA data.
    - `error`: Any error that occurred during the request.

#### 7. GetKAMA

- **Description**: Retrieves KAMA data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the KAMA.
    - `SeriesType`: The series type for the KAMA.
    - `Month`: The month for the KAMA.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the KAMA data.
    - `error`: Any error that occurred during the request.

#### 8. GetMAMA

- **Description**: Retrieves MAMA data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the MAMA.
    - `SeriesType`: The series type for the MAMA.
    - `Month`: The month for the MAMA.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the MAMA data.
    - `error`: Any error that occurred during the request.

#### 9. GetVWAP Premium

- **Description**: Retrieves VWAP Premium data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the VWAP Premium.
    - `SeriesType`: The series type for the VWAP Premium.
    - `Month`: The month for the VWAP Premium.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the VWAP Premium data.
    - `error`: Any error that occurred during the request.

#### 10. GetT3

- **Description**: Retrieves T3 data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the T3.
    - `SeriesType`: The series type for the T3.
    - `Month`: The month for the T3.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the T3 data.
    - `error`: Any error that occurred during the request.

#### 11. GetMACD

- **Description**: Retrieves MACD data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the MACD.
    - `SeriesType`: The series type for the MACD.
    - `Month`: The month for the MACD.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the MACD data.
    - `error`: Any error that occurred during the request.

#### 12. GetMACDEXT

- **Description**: Retrieves MACDEXT data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the MACDEXT.
    - `SeriesType`: The series type for the MACDEXT.
    - `Month`: The month for the MACDEXT.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the MACDEXT data.
    - `error`: Any error that occurred during the request.

#### 13. GetSTOCH Trending

- **Description**: Retrieves STOCH Trending data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the STOCH Trending.
    - `SeriesType`: The series type for the STOCH Trending.
    - `Month`: The month for the STOCH Trending.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the STOCH Trending data.
    - `error`: Any error that occurred during the request.

#### 14. GetSTOCHF

- **Description**: Retrieves STOCHF data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the STOCHF.
    - `SeriesType`: The series type for the STOCHF.
    - `Month`: The month for the STOCHF.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the STOCHF data.
    - `error`: Any error that occurred during the request.

#### 15. GetRSI Trending

- **Description**: Retrieves RSI Trending data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the RSI Trending.
    - `SeriesType`: The series type for the RSI Trending.
    - `Month`: The month for the RSI Trending.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the RSI Trending data.
    - `error`: Any error that occurred during the request.

#### 16. GetSTOCHRSI

- **Description**: Retrieves STOCHRSI data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the STOCHRSI.
    - `SeriesType`: The series type for the STOCHRSI.
    - `Month`: The month for the STOCHRSI.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the STOCHRSI data.
    - `error`: Any error that occurred during the request.

#### 17. GetWILLR

- **Description**: Retrieves WILLR data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the WILLR.
    - `SeriesType`: The series type for the WILLR.
    - `Month`: The month for the WILLR.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the WILLR data.
    - `error`: Any error that occurred during the request.

#### 18. GetADX Trending

- **Description**: Retrieves ADX Trending data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the ADX Trending.
    - `SeriesType`: The series type for the ADX Trending.
    - `Month`: The month for the ADX Trending.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the ADX Trending data.
    - `error`: Any error that occurred during the request.

#### 19. GetADXR

- **Description**: Retrieves ADXR data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the ADXR.
    - `SeriesType`: The series type for the ADXR.
    - `Month`: The month for the ADXR.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the ADXR data.
    - `error`: Any error that occurred during the request.

#### 20. GetAROON

- **Description**: Retrieves AROON data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the AROON.
    - `SeriesType`: The series type for the AROON.
    - `Month`: The month for the AROON.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the AROON data.
    - `error`: Any error that occurred during the request.

#### 21. GetBBANDS

- **Description**: Retrieves BBANDS data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the BBANDS.
    - `SeriesType`: The series type for the BBANDS.
    - `Month`: The month for the BBANDS.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the BBANDS data.
    - `error`: Any error that occurred during the request.

#### 22. GetAD

- **Description**: Retrieves AD data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the AD.
    - `SeriesType`: The series type for the AD.
    - `Month`: The month for the AD.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the AD data.
    - `error`: Any error that occurred during the request.

#### 23. GetOBV

- **Description**: Retrieves OBV data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the OBV.
    - `SeriesType`: The series type for the OBV.
    - `Month`: The month for the OBV.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the OBV data.
    - `error`: Any error that occurred during the request.

#### 24. GetHT_TRENDLINE

- **Description**: Retrieves HT_TRENDLINE data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the HT_TRENDLINE.
    - `SeriesType`: The series type for the HT_TRENDLINE.
    - `Month`: The month for the HT_TRENDLINE.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the HT_TRENDLINE data.
    - `error`: Any error that occurred during the request.

#### 25. GetHT_SINE

- **Description**: Retrieves HT_SINE data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the HT_SINE.
    - `SeriesType`: The series type for the HT_SINE.
    - `Month`: The month for the HT_SINE.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the HT_SINE data.
    - `error`: Any error that occurred during the request.

#### 26. GetHT_TRENDMODE

- **Description**: Retrieves HT_TRENDMODE data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the HT_TRENDMODE.
    - `SeriesType`: The series type for the HT_TRENDMODE.
    - `Month`: The month for the HT_TRENDMODE.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the HT_TRENDMODE data.
    - `error`: Any error that occurred during the request.

#### 27. GetHT_DCPERIOD

- **Description**: Retrieves HT_DCPERIOD data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the HT_DCPERIOD.
    - `SeriesType`: The series type for the HT_DCPERIOD.
    - `Month`: The month for the HT_DCPERIOD.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the HT_DCPERIOD data.
    - `error`: Any error that occurred during the request.

#### 28. GetHT_DCPHASE

- **Description**: Retrieves HT_DCPHASE data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the HT_DCPHASE.
    - `SeriesType`: The series type for the HT_DCPHASE.
    - `Month`: The month for the HT_DCPHASE.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the HT_DCPHASE data.
    - `error`: Any error that occurred during the request.

#### 29. GetHT_PHASOR

- **Description**: Retrieves HT_PHASOR data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the HT_PHASOR.
    - `SeriesType`: The series type for the HT_PHASOR.
    - `Month`: The month for the HT_PHASOR.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the HT_PHASOR data.
    - `error`: Any error that occurred during the request.

#### Momentum Indicators:

#### 1. GetAPO

- **Description**: Retrieves APO data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the APO.
    - `SeriesType`: The series type for the APO.
    - `Month`: The month for the APO.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the APO data.
    - `error`: Any error that occurred during the request.

#### 2. GetPPO

- **Description**: Retrieves PPO data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the PPO.
    - `SeriesType`: The series type for the PPO.
    - `Month`: The month for the PPO.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the PPO data.
    - `error`: Any error that occurred during the request.

#### 3. GetMOM

- **Description**: Retrieves MOM data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the MOM.
    - `SeriesType`: The series type for the MOM.
    - `Month`: The month for the MOM.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the MOM data.
    - `error`: Any error that occurred during the request.

#### 4. GetBOP

- **Description**: Retrieves BOP data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the BOP.
    - `SeriesType`: The series type for the BOP.
    - `Month`: The month for the BOP.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the BOP data.
    - `error`: Any error that occurred during the request.

#### 5. GetROC

- **Description**: Retrieves ROC data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the ROC.
    - `SeriesType`: The series type for the ROC.
    - `Month`: The month for the ROC.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the ROC data.
    - `error`: Any error that occurred during the request.

#### 6. GetROCR

- **Description**: Retrieves ROCR data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the ROCR.
    - `SeriesType`: The series type for the ROCR.
    - `Month`: The month for the ROCR.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the ROCR data.
    - `error`: Any error that occurred during the request.

#### 7. GetMFI

- **Description**: Retrieves MFI data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the MFI.
    - `SeriesType`: The series type for the MFI.
    - `Month`: The month for the MFI.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the MFI data.
    - `error`: Any error that occurred during the request.

#### 8. GetTRIX

- **Description**: Retrieves TRIX data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the TRIX.
    - `SeriesType`: The series type for the TRIX.
    - `Month`: The month for the TRIX.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the TRIX data.
    - `error`: Any error that occurred during the request.

#### 9. GetULTOSC

- **Description**: Retrieves ULTOSC data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the ULTOSC.
    - `SeriesType`: The series type for the ULTOSC.
    - `Month`: The month for the ULTOSC.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the ULTOSC data.
    - `error`: Any error that occurred during the request.

#### 10. GetDX

- **Description**: Retrieves DX data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the DX.
    - `SeriesType`: The series type for the DX.
    - `Month`: The month for the DX.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the DX data.
    - `error`: Any error that occurred during the request.

#### 11. GetMINUS_DI

- **Description**: Retrieves MINUS_DI data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the MINUS_DI.
    - `SeriesType`: The series type for the MINUS_DI.
    - `Month`: The month for the MINUS_DI.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the MINUS_DI data.
    - `error`: Any error that occurred during the request.

#### 12. GetPLUS_DI

- **Description**: Retrieves PLUS_DI data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the PLUS_DI.
    - `SeriesType`: The series type for the PLUS_DI.
    - `Month`: The month for the PLUS_DI.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the PLUS_DI data.
    - `error`: Any error that occurred during the request.

#### 13. GetMINUS_DM

- **Description**: Retrieves MINUS_DM data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the MINUS_DM.
    - `SeriesType`: The series type for the MINUS_DM.
    - `Month`: The month for the MINUS_DM.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the MINUS_DM data.
    - `error`: Any error that occurred during the request.

#### 14. GetPLUS_DM

- **Description**: Retrieves PLUS_DM data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the PLUS_DM.
    - `SeriesType`: The series type for the PLUS_DM.
    - `Month`: The month for the PLUS_DM.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the PLUS_DM data.
    - `error`: Any error that occurred during the request.

### Volume Indicators:

#### 1. GetCCI Trending

- **Description**: Retrieves CCI Trending data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the CCI Trending.
    - `SeriesType`: The series type for the CCI Trending.
    - `Month`: The month for the CCI Trending.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the CCI Trending data.
    - `error`: Any error that occurred during the request.

#### 2. GetCMO

- **Description**: Retrieves CMO data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the CMO.
    - `SeriesType`: The series type for the CMO.
    - `Month`: The month for the CMO.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the CMO data.
    - `error`: Any error that occurred during the request.

#### 3. GetAROONOSC

- **Description**: Retrieves AROONOSC data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the AROONOSC.
    - `SeriesType`: The series type for the AROONOSC.
    - `Month`: The month for the AROONOSC.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the AROONOSC data.
    - `error`: Any error that occurred during the request.

#### 4. GetMIDPOINT

- **Description**: Retrieves MIDPOINT data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the MIDPOINT.
    - `SeriesType`: The series type for the MIDPOINT.
    - `Month`: The month for the MIDPOINT.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the MIDPOINT data.
    - `error`: Any error that occurred during the request.

#### 5. GetMIDPRICE

- **Description**: Retrieves MIDPRICE data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the MIDPRICE.
    - `SeriesType`: The series type for the MIDPRICE.
    - `Month`: The month for the MIDPRICE.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the MIDPRICE data.
    - `error`: Any error that occurred during the request.

#### 6. GetSAR

- **Description**: Retrieves SAR data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the SAR.
    - `SeriesType`: The series type for the SAR.
    - `Month`: The month for the SAR.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the SAR data.
    - `error`: Any error that occurred during the request.

#### 7. GetTRANGE

- **Description**: Retrieves TRANGE data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the TRANGE.
    - `SeriesType`: The series type for the TRANGE.
    - `Month`: The month for the TRANGE.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the TRANGE data.
    - `error`: Any error that occurred during the request.

#### 8. GetATR

- **Description**: Retrieves ATR data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the ATR.
    - `SeriesType`: The series type for the ATR.
    - `Month`: The month for the ATR.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the ATR data.
    - `error`: Any error that occurred during the request.

#### 9. GetNATR

- **Description**: Retrieves NATR data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the NATR.
    - `SeriesType`: The series type for the NATR.
    - `Month`: The month for the NATR.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the NATR data.
    - `error`: Any error that occurred during the request.

#### 10. GetADOSC

- **Description**: Retrieves ADOSC data.

- **Input**:
  - `params models.IndicatorParams`: Configuration parameters for fetching the data.
    - `Function`: The function type for the API request.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval for data points.
    - `TimePeriod`: The time period for the ADOSC.
    - `SeriesType`: The series type for the ADOSC.
    - `Month`: The month for the ADOSC.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    - `models.IndicatorResponse`: A structured representation of the ADOSC data.
    - `error`: Any error that occurred during the request.

### Time Series

#### 1. GetIntraday

- **Description**: Retrieves intraday data.

- **Input**:
  - `params models.TimeSeriesParams`: Configuration parameters for fetching the data.
    - `Symbol`: The symbol of the stock to fetch.
    - `Interval`: Time interval between two consecutive data points in the time series.
    - `Month`: The month for the time series.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).

- **Output**:
    
     - `models.TimeSeriesIntraday`: A structured representation of the intraday data.
    - `error`: Any error that occurred during the request.

#### 2. GetDaily

- **Description**: Retrieves daily data.

- **Input**:
  - `params models.TimeSeriesParams`: Configuration parameters for fetching the data.
    - `Symbol`: The symbol of the stock to fetch.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).
    - `Month`: The month for the time series.

- **Output**:
    - `models.TimeSeriesDaily`: A structured representation of the daily data.
    - `error`: Any error that occurred during the request.

#### 3. GetDailyAdjusted

- **Description**: Retrieves daily adjusted data.

- **Input**:
  - `params models.TimeSeriesParams`: Configuration parameters for fetching the data.
    - `Symbol`: The symbol of the stock to fetch.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).
    - `Month`: The month for the time series.

- **Output**:
    - `models.TimeSeriesDailyAdjusted`: A structured representation of the daily adjusted data.
    - `error`: Any error that occurred during the request.

#### 4. GetWeekly

- **Description**: Retrieves weekly data.

- **Input**:
  - `params models.TimeSeriesParams`: Configuration parameters for fetching the data.
    - `Symbol`: The symbol of the stock to fetch.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).
    - `Month`: The month for the time series.

- **Output**:
    - `models.TimeSeriesWeekly`: A structured representation of the weekly data.
    - `error`: Any error that occurred during the request.

#### 5. GetWeeklyAdjusted

- **Description**: Retrieves weekly adjusted data.

- **Input**:
  - `params models.TimeSeriesParams`: Configuration parameters for fetching the data.
    - `Symbol`: The symbol of the stock to fetch.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).
    - `Month`: The month for the time series.

- **Output**:
    - `models.TimeSeriesWeeklyAdjusted`: A structured representation of the weekly adjusted data.
    - `error`: Any error that occurred during the request.

#### 6. GetMonthly

- **Description**: Retrieves monthly data.

- **Input**:
  - `params models.TimeSeriesParams`: Configuration parameters for fetching the data.
    - `Symbol`: The symbol of the stock to fetch.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).
    - `Month`: The month for the time series.

- **Output**:

    - `models.TimeSeriesMonthly`: A structured representation of the monthly data.
    - `error`: Any error that occurred during the request.

#### 7. GetMonthlyAdjusted

- **Description**: Retrieves monthly adjusted data.

- **Input**:
  - `params models.TimeSeriesParams`: Configuration parameters for fetching the data.
    - `Symbol`: The symbol of the stock to fetch.
    - `OutputSize`: compact for 100 data points, full for max
    - `DataType`: Expected data type (e.g., JSON, CSV).
    - `Month`: The month for the time series.

- **Output**:
    - `models.TimeSeriesMonthlyAdjusted`: A structured representation of the monthly adjusted data.
    - `error`: Any error that occurred during the request.

#### 8. GetQuoteEndpoint

- **Description**: Retrieves quote endpoint data.

- **Input**:
  - `params models.QuoteEndpointParams`: Configuration parameters for fetching the data.
    - `Symbol`: The symbol of the stock to fetch.
    - `Open`: The open price of the day.
    - `High`: The high price of the day.
    - `Low`: The low price of the day.
    - `Price`: The price of the day.
    - `Volume`: The volume of the day.
    - `LatestTradingDay`: The latest trading day.
    - `PreviousClose`: The previous close price.
    - `Change`: The change in price.
    - `ChangePercent`: The change in percentage.

## Models and Structures

### Crypto Models

#### CryptoOHLCParams

-**Description**: This model represents the parameters required to fetch the Open, High, Low, and Close (OHLC) data for a cryptocurrency from the Alpha Vantage API.

- `Function`: Specifies the function to be used for the API request. This will define which kind of data or indicator you want to fetch.
- `Symbol`: Represents the symbol of the cryptocurrency. It's the code by which the cryptocurrency is identified.
- `Interval`: Specifies the time interval between consecutive data points in the fetched data, such as `1min`, `5min`, `15min`, etc.
- `Market`: Represents the market code of the cryptocurrency, such as `USD`, `EUR`, etc.
- `DataType`: Defines the format in which data should be returned, such as `JSON` or `CSV`.
- `OutputSize`: Specifies the size of the data set to be returned. For instance, "compact" might return the last 100 data points, while "full" will return the entire available data set.

#### CurrencyExchangeParams

-**Description**: This model represents the parameters needed to fetch the currency exchange rate.

- `FromCurrency`: The currency code you want to convert from.
- `ToCurrency`: The currency code you want to convert to.

#### CryptoExchangeRateParams

This model is designed for fetching the exchange rate between two cryptocurrencies.

- `Function`: Specifies the function to use for the API request.
- `FromCurrency`: The source cryptocurrency code.
- `ToCurrency`: The target cryptocurrency code you want the exchange rate for.
- `DataType`: Specifies the format in which data should be returned.

#### CurrencyExchangeRateResponse

-**Description**: This model represents the response received when querying for the currency exchange rate.

- `ExchangeRateInfo`: Contains detailed information about the exchange rate, including the involved currencies, actual rate, bid and ask prices, and more.

#### ExchangeRateInfo

This model provides detailed information about a currency exchange rate.

- `FromCurrencyCode`: The source currency code.
- `FromCurrencyName`: The full name of the source currency.
- `ToCurrencyCode`: The target currency code.
- `ToCurrencyName`: The full name of the target currency.
- `ExchangeRate`: The current exchange rate between the source and target currencies.
- `LastRefreshed`: The timestamp of when this data was last updated.
- `TimeZone`: The time zone in which the data is presented.
- `BidPrice`: The current bid price for the currency.
- `AskPrice`: The current ask price for the currency.

#### CryptoSeriesResponse

-**Description**: This model represents the response data structure for the OHLC data of a cryptocurrency.

- `MetaData`: Contains metadata about the returned dataset, including information about the cryptocurrency, market, and other related details.
- `TimeSeries`: An array containing the actual OHLC data for each time point.
- `IntervalLabel`: Label of the time interval used for the data points.

#### CryptoMetaData

-**Description**: This model provides metadata information about the returned dataset of a cryptocurrency.

- `Information`: General information about the dataset.
- `DigitalCurrencyCode`: The code by which the cryptocurrency is identified.
- `DigitalCurrencyName`: The full name of the cryptocurrency.
- `MarketCode`: The code of the market where the cryptocurrency is traded.
- `MarketName`: The name of the market where the cryptocurrency is traded.
- `LastRefreshed`: The timestamp of when this data was last updated.
- `TimeZone`: The time zone in which the data is presented.

#### CryptoTimeSeriesData

-**Description**: This model provides the OHLC data for a cryptocurrency at a specific time point.

- `Timestamp`: The time at which the data was recorded.
- `Open`: The opening price of the cryptocurrency at this time point.
- `High`: The highest price of the cryptocurrency during this interval.
- `Low`: The lowest price of the cryptocurrency during this interval.
- `Close`: The closing price of the cryptocurrency at this time point.
- `Volume`: The trading volume of the cryptocurrency during this interval.
- `MarketCap`: The market capitalization of the cryptocurrency at this time point.

### Indicator Models

#### IndicatorParams

This model represents the parameters required to fetch the technical indicator data for a cryptocurrency or any other security from the Alpha Vantage API.

- `Function`: Specifies the type of technical indicator to fetch, such as "SMA", "EMA", "RSI", etc.
- `Symbol`: Represents the symbol of the security (e.g., a cryptocurrency, stock) for which the indicator data is required.
- `Interval`: Specifies the time interval between consecutive data points in the fetched data, such as `1min`, `5min`, `15min`, etc.
- `TimePeriod`: The number of data points used to calculate each indicator value. For instance, for an SMA (Simple Moving Average) of 20 days, the TimePeriod would be 20.
- `SeriesType`: Defines the type of price or value to use in calculations. It can be `close`, `open`, `high`, `low`, etc.
- `Month`: Specifies the month of the fiscal year. This is used primarily for functions that require a specific fiscal month as an input.
- `OutputSize`: Specifies the size of the data set to be returned. For instance, "compact" might return the last 100 data points, while "full" will return the entire available data set.
- `DataType`: Defines the format in which data should be returned, such as `JSON` or `CSV`.

#### IndicatorResponse

This model represents the response received when querying for a specific technical indicator.

- `MetaData`: Contains metadata information about the indicator data, such as information about the underlying security, time zone, and other related details.
- `IndicatorValues`: An array that contains the actual indicator data for each time point.

#### IndicatorValue

This model provides the value of the technical indicator at a specific time point.

- `Timestamp`: The time at which the indicator value was recorded.
- `Values`: A map where the key represents the name of the indicator (e.g., "SMA", "EMA") and the value is the actual indicator value at that specific time point.

The technical indicator models and structures enable the retrieval, parsing, and representation of various technical indicators from the Alpha Vantage API. These structures make it easier to work with different types of indicators and visualize or analyze them as needed.

### Time Series Models

#### TimeSeriesMetaData
This structure holds metadata information related to the fetched time series data.

- `Information`: A brief description of the dataset being accessed.
- `Symbol`: The symbol of the financial instrument being queried.
- `LastRefreshed`: The time and date of the last data update.
- `Interval`: Time interval between consecutive data points (e.g., `1min`, `5min`, `15min`).
- `OutputSize`: Defines the size of the data set, such as "compact" or "full".
- `TimeZone`: Indicates the time zone for the given data.
- `TimePeriod`: Represents the duration over which data points are aggregated.
- `SeriesType`: Type of price or value data used in calculations (e.g., `close`, `open`, `high`, `low`).
- `VolumeFactor`: An optional field that may be present, depending on the dataset.

#### TimeSeriesParams
Holds parameters required when querying for time series data.

- `Symbol`: Symbol of the financial instrument being queried.
- `Interval`: Time interval between consecutive data points.
- `Month`: Month specification for specific data fetch purposes.
- `OutputSize`: The desired size of the output dataset.
- `DataType`: Preferred format for the returned data.

#### OHLCV
Represents the Open, High, Low, Close, and Volume data for a particular time.

- `Timestamp`: The specific time this data pertains to.
- `Open`, `High`, `Low`, `Close`: Represents the opening, highest, lowest, and closing prices, respectively.
- `Volume`: The trading volume for that particular time frame.

#### AdjustedOHLCV
An extension of OHLCV which includes data about the adjusted close price and dividends.

- `AdjustedClose`: Closing price after adjustments for all applicable splits and dividend distributions.
- `Dividend`: Amount of dividend distributed at that time point.

#### TimeSeriesIntraday
Time series data for intraday intervals.

- `MetaData`: Contains metadata related to the time series data.
- `TimeSeries`: An array of OHLCV data points.

#### TimeSeriesDaily
Time series data on a daily interval.

#### TimeSeriesDailyAdjusted
Time series data on a daily interval, including adjustments.

#### TimeSeriesWeekly
Time series data on a weekly interval.

#### TimeSeriesWeeklyAdjusted
Time series data on a weekly interval, including adjustments.

#### TimeSeriesMonthly
Time series data on a monthly interval.

#### TimeSeriesMonthlyAdjusted
Time series data on a monthly interval, including adjustments.

#### Quote
This represents a snapshot of a financial instrument's trading data.

- `Symbol`: The symbol of the financial instrument.
- `Open`: The opening price for the most recent trading session.
- `High`: The highest traded price during the session.
- `Low`: The lowest traded price during the session.
- `Price`: The last traded price or the current price.
- `Volume`: The number of shares or contracts traded in the current session.
- `LatestTradingDay`: The most recent day of trading.
- `PreviousClose`: The closing price of the previous session.
- `Change`: The difference between the last price and the previous close price.
- `ChangePercent`: The change in terms of percentage.

The Time Series models facilitate the fetching, representation, and analysis of financial time series data across various intervals and types. They are structured to allow for easy access and understanding of the core data points that traders, investors, and analysts frequently utilize.

## Example Usage

In the following example, we showcase how to fetch data for Cryptocurrency (Bitcoin), TimeSeries (Intraday for MSFT), and Bollinger Bands Indicator for MSFT.

To begin with, set your API key as an environment variable. This ensures security and ease of changing the key without altering the code. If you are running your program in a terminal or command line, set the environment variable like this:

```bash
export API_KEY=your_api_key
```

Then, the Go program to access the data is as follows:

```go
package main

import (
	"fmt"
	"os"
	"github.com/masonJamesWheeler/alpha-vantage-go-wrapper/models"
	"github.com/masonJamesWheeler/alpha-vantage-go-wrapper/client"
)

func main() {
	apiKey := os.Getenv("API_KEY") // Fetch the environment variable
	cli := client.NewClient(apiKey)
	
	cryptoParams := models.CryptoParams{
		Symbol: "BTC",
		Interval: "1min",
		Market: "USD",
		DataType: "json",
	}

	tsParams := models.TimeSeriesParams{
		Symbol: "MSFT",
		Interval: "1min",
		OutputSize: "compact",
		DataType: "json",
	}

	idParams := models.IndicatorParams{
		Symbol: "MSFT",
		Interval: "1min",
		TimePeriod: 60,
		SeriesType: "close",
		OutputSize: "compact",
		DataType: "json",
	}

	cryptoResponse, err := cli.GetCryptoDaily(cryptoParams)
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println(cryptoResponse)

	tsResponse, err := cli.GetIntraday(tsParams)
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println(tsResponse)

	idResponse, err := cli.GetBBANDS(idParams)
	if err != nil {
		fmt.Println(err)
	}
	fmt.Println(idResponse)
}
```

Given the above code, if the API calls are successful, the output format you can expect is as below:

```
Daily Prices and Volumes for Digital Currency
Digital Currency: Bitcoin (BTC)
Market: United States Dollar (USD)
Last Refreshed: 2023-09-11 00:00:00
Time Zone: UTC

Time                     Open                High                Low                 Close               Volume              MarketCap           
=================================================================================================================================================
2020-12-16 00:00:00      19426.43            21560.00            19278.60            21335.52            114306.34           114306.34           

...

Intraday (1min) open, high, low, close prices and volume
Symbol: MSFT
Last Refreshed: 2023-09-08 19:59:00
Interval: 1min
Output Size: Compact
Time Zone: US/Eastern

Time                     Open           High           Low            Close          Volume         
====================================================================================================
2023-09-08 17:59:00      334.66         334.67         334.66         334.66         44             

...

Bollinger Bands (BBANDS)
Symbol: MSFT
Last Refreshed: 2023-09-08 19:59:00
Interval: 1min
Output Size: 
Time Zone: 

Time                    Real Upper Band Real Middle Band Real Lower Band
=====================================================================
2023-08-18 05:01:00              316.13         315.45         314.77

...
```

This structure provides a readable display of the fetched data. With this, users can easily comprehend and process the obtained financial metrics.

## Contribution and Support

I am very grateful to recieve contributions! If you find any bugs or have any suggestions for improvement, please open an issue on GitHub. If you wish to contribute, please feel free to open a pull request or email me at [masewheeler@outlook.com](mailto:masewheeler@outlook.com).

## License and Acknowledgments

This project is licensed under MIT License.

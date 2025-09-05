<template>
  <div class="symbol-card" :class="{ 'positive': isPositive, 'negative': isNegative }">
    <div class="symbol-header">
      <h3 class="symbol">{{ symbol }}</h3>
      <span class="company">{{ companyName }}</span>
    </div>
    <div class="price-info">
      <div class="current-price">${{ currentPrice }}</div>
      <div class="change" :class="changeClass">
        <span class="change-amount">${{ Math.abs(change) }}</span>
        <span class="change-percent">({{ changePercent }}%)</span>
      </div>
    </div>
    <div class="additional-info">
      <div class="info-item">
        <span class="label">Volume:</span>
        <span class="value">{{ formatVolume(volume) }}</span>
      </div>
      <div class="info-item">
        <span class="label">Market Cap:</span>
        <span class="value">{{ formatMarketCap(marketCap) }}</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'SymbolCard',
  props: {
    symbol: {
      type: String,
      required: true
    },
    companyName: {
      type: String,
      required: true
    },
    currentPrice: {
      type: Number,
      required: true
    },
    change: {
      type: Number,
      required: true
    },
    changePercent: {
      type: String,
      required: true
    },
    volume: {
      type: Number,
      default: 0
    },
    marketCap: {
      type: Number,
      default: 0
    }
  },
  computed: {
    isPositive() {
      return this.change > 0
    },
    isNegative() {
      return this.change < 0
    },
    changeClass() {
      return {
        'positive': this.isPositive,
        'negative': this.isNegative
      }
    }
  },
  methods: {
    formatVolume(volume) {
      if (volume >= 1e9) return (volume / 1e9).toFixed(2) + 'B'
      if (volume >= 1e6) return (volume / 1e6).toFixed(2) + 'M'
      if (volume >= 1e3) return (volume / 1e3).toFixed(2) + 'K'
      return volume.toLocaleString()
    },
    formatMarketCap(marketCap) {
      if (marketCap >= 1e12) return '$' + (marketCap / 1e12).toFixed(2) + 'T'
      if (marketCap >= 1e9) return '$' + (marketCap / 1e9).toFixed(2) + 'B'
      if (marketCap >= 1e6) return '$' + (marketCap / 1e6).toFixed(2) + 'M'
      return '$' + marketCap.toLocaleString()
    }
  }
}
</script>

<style scoped>
.symbol-card {
  background: white;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  border: 2px solid transparent;
  transition: all 0.3s ease;
}

.symbol-card:hover {
  box-shadow: 0 4px 16px rgba(0, 0, 0, 0.15);
  transform: translateY(-2px);
}

.symbol-card.positive {
  border-color: #4CAF50;
}

.symbol-card.negative {
  border-color: #f44336;
}

.symbol-header {
  margin-bottom: 1rem;
}

.symbol {
  margin: 0 0 0.5rem 0;
  font-size: 1.5rem;
  font-weight: bold;
  color: #333;
}

.company {
  color: #666;
  font-size: 0.9rem;
}

.price-info {
  margin-bottom: 1rem;
}

.current-price {
  font-size: 1.8rem;
  font-weight: bold;
  color: #333;
  margin-bottom: 0.5rem;
}

.change {
  font-size: 1rem;
  font-weight: 600;
}

.change.positive {
  color: #4CAF50;
}

.change.negative {
  color: #f44336;
}

.change::before {
  content: '↑ ';
}

.change.negative::before {
  content: '↓ ';
}

.additional-info {
  border-top: 1px solid #eee;
  padding-top: 1rem;
}

.info-item {
  display: flex;
  justify-content: space-between;
  margin-bottom: 0.5rem;
}

.label {
  color: #666;
  font-size: 0.9rem;
}

.value {
  color: #333;
  font-weight: 500;
  font-size: 0.9rem;
}
</style>

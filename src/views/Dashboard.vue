<template>
  <div class="dashboard">
    <div class="dashboard-header">
      <h1>Trading Dashboard</h1>
      <p>Latest symbols and market data</p>
    </div>
    
    <div class="controls">
      <div class="search-box">
        <input 
          v-model="searchQuery" 
          type="text" 
          placeholder="Search symbols..."
          class="search-input"
        />
      </div>
      <button @click="refreshData" class="refresh-btn" :disabled="loading">
        {{ loading ? 'Loading...' : 'Refresh Data' }}
      </button>
    </div>

    <div v-if="loading" class="loading">
      <div class="spinner"></div>
      <p>Loading market data...</p>
    </div>

    <div v-else-if="filteredSymbols.length === 0" class="no-data">
      <p>No symbols found. Try adjusting your search or refresh the data.</p>
    </div>

    <div v-else class="symbols-grid">
      <SymbolCard
        v-for="symbol in filteredSymbols"
        :key="symbol.symbol"
        :symbol="symbol.symbol"
        :company-name="symbol.companyName"
        :current-price="symbol.currentPrice"
        :change="symbol.change"
        :change-percent="symbol.changePercent"
        :volume="symbol.volume"
        :market-cap="symbol.marketCap"
      />
    </div>
  </div>
</template>

<script>
import SymbolCard from '../components/SymbolCard.vue'

export default {
  name: 'Dashboard',
  components: {
    SymbolCard
  },
  data() {
    return {
      searchQuery: '',
      loading: false,
      symbols: [
        {
          symbol: 'AAPL',
          companyName: 'Apple Inc.',
          currentPrice: 182.75,
          change: 2.45,
          changePercent: '+1.36',
          volume: 45123000,
          marketCap: 2890000000000
        },
        {
          symbol: 'GOOGL',
          companyName: 'Alphabet Inc.',
          currentPrice: 138.25,
          change: -1.22,
          changePercent: '-0.87',
          volume: 28456000,
          marketCap: 1750000000000
        },
        {
          symbol: 'MSFT',
          companyName: 'Microsoft Corporation',
          currentPrice: 415.30,
          change: 5.67,
          changePercent: '+1.38',
          volume: 22789000,
          marketCap: 3100000000000
        },
        {
          symbol: 'AMZN',
          companyName: 'Amazon.com Inc.',
          currentPrice: 145.88,
          change: -2.14,
          changePercent: '-1.45',
          volume: 35678000,
          marketCap: 1520000000000
        },
        {
          symbol: 'TSLA',
          companyName: 'Tesla Inc.',
          currentPrice: 248.50,
          change: 8.92,
          changePercent: '+3.72',
          volume: 89456000,
          marketCap: 789000000000
        },
        {
          symbol: 'NVDA',
          companyName: 'NVIDIA Corporation',
          currentPrice: 468.75,
          change: 12.34,
          changePercent: '+2.71',
          volume: 67123000,
          marketCap: 1150000000000
        }
      ]
    }
  },
  computed: {
    filteredSymbols() {
      if (!this.searchQuery) {
        return this.symbols
      }
      const query = this.searchQuery.toLowerCase()
      return this.symbols.filter(symbol => 
        symbol.symbol.toLowerCase().includes(query) ||
        symbol.companyName.toLowerCase().includes(query)
      )
    }
  },
  methods: {
    async refreshData() {
      this.loading = true
      // Simulate API call delay
      await new Promise(resolve => setTimeout(resolve, 1500))
      
      // In a real app, you would fetch data from an API here
      // For demo purposes, we'll just update the existing data with random changes
      this.symbols = this.symbols.map(symbol => {
        const randomChange = (Math.random() - 0.5) * 10 // Random change between -5 and +5
        const newPrice = Math.max(0, symbol.currentPrice + randomChange)
        const changePercent = ((randomChange / symbol.currentPrice) * 100).toFixed(2)
        
        return {
          ...symbol,
          currentPrice: parseFloat(newPrice.toFixed(2)),
          change: parseFloat(randomChange.toFixed(2)),
          changePercent: randomChange >= 0 ? `+${changePercent}` : changePercent
        }
      })
      
      this.loading = false
    }
  },
  mounted() {
    // Auto-refresh data every 30 seconds
    this.refreshInterval = setInterval(() => {
      if (!this.loading) {
        this.refreshData()
      }
    }, 30000)
  },
  beforeUnmount() {
    if (this.refreshInterval) {
      clearInterval(this.refreshInterval)
    }
  }
}
</script>

<style scoped>
.dashboard {
  max-width: 1200px;
  margin: 0 auto;
}

.dashboard-header {
  text-align: center;
  margin-bottom: 2rem;
}

.dashboard-header h1 {
  color: #333;
  font-size: 2.5rem;
  margin-bottom: 0.5rem;
}

.dashboard-header p {
  color: #666;
  font-size: 1.1rem;
}

.controls {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2rem;
  gap: 1rem;
}

.search-box {
  flex: 1;
  max-width: 400px;
}

.search-input {
  width: 100%;
  padding: 0.75rem 1rem;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 1rem;
  transition: border-color 0.3s;
}

.search-input:focus {
  outline: none;
  border-color: #4CAF50;
}

.refresh-btn {
  background-color: #4CAF50;
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.3s;
}

.refresh-btn:hover:not(:disabled) {
  background-color: #45a049;
}

.refresh-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.loading {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 3rem;
  text-align: center;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #4CAF50;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-bottom: 1rem;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.no-data {
  text-align: center;
  padding: 3rem;
  color: #666;
}

.symbols-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
  gap: 1.5rem;
  margin-top: 1rem;
}

@media (max-width: 768px) {
  .controls {
    flex-direction: column;
    align-items: stretch;
  }
  
  .search-box {
    max-width: none;
    margin-bottom: 1rem;
  }
  
  .symbols-grid {
    grid-template-columns: 1fr;
  }
}
</style>

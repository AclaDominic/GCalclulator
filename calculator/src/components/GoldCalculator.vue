<script setup>
import { reactive } from "vue";

const vatRate = 0.12;

const calculators = reactive([
  { label: "24K Gold", carat: 24, goldRate: 0, grams: 0, makingCharge: 0 },
  { label: "22K Gold", carat: 22, goldRate: 0, grams: 0, makingCharge: 0 },
  { label: "21K Gold", carat: 21, goldRate: 0, grams: 0, makingCharge: 0 },
  { label: "18K Gold", carat: 18, goldRate: 0, grams: 0, makingCharge: 0 },
  { label: "14K Gold", carat: 14, goldRate: 0, grams: 0, makingCharge: 0 },
  { label: "10K Gold", carat: 10, goldRate: 0, grams: 0, makingCharge: 0 },
  { label: "6K Gold", carat: 6, goldRate: 0, grams: 0, makingCharge: 0 },
]);

function subtotal(c) {
  return c.goldRate * c.grams + c.makingCharge;
}

function vat(c) {
  return subtotal(c) * vatRate;
}

function total(c) {
  return subtotal(c) + vat(c);
}
</script>

<template>
  <h2>Gold Price Calculator</h2>

  <div class="calculator-grid">
    <div v-for="c in calculators" :key="c.carat" class="calculator-card">
      <h3>{{ c.label }} Calculator</h3>

      <label>
        Enter Current Gold Rate (₱ per gram)
        <small
          style="
            display: block;
            font-weight: normal;
            color: #666;
            margin-top: 2px;
          "
        >
          Please input the current market gold price per gram for {{ c.label }}
        </small>
      </label>
      <input type="number" v-model.number="c.goldRate" min="0" step="0.01" />

      <label>
        Enter Number of Grams
        <small
          style="
            display: block;
            font-weight: normal;
            color: #666;
            margin-top: 2px;
          "
        >
          How many grams of gold you want to calculate for
        </small>
      </label>
      <input type="number" v-model.number="c.grams" min="0" step="0.01" />

      <label>
        Enter Rating / Making Charge (₱)
        <small
          style="
            display: block;
            font-weight: normal;
            color: #666;
            margin-top: 2px;
          "
        >
          Additional cost for making or rating charge
        </small>
      </label>
      <input
        type="number"
        v-model.number="c.makingCharge"
        min="0"
        step="0.01"
      />

      <hr />

      <p>
        Subtotal (Gold Rate × Grams + Making Charge):
        <strong>₱{{ subtotal(c).toFixed(2) }}</strong>
      </p>
      <p>
        VAT (12%): <strong>₱{{ vat(c).toFixed(2) }}</strong>
      </p>
      <p>
        <strong>Total Price: ₱{{ total(c).toFixed(2) }}</strong>
      </p>
    </div>
  </div>
</template>

<style scoped>
.calculator-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.calculator-card:last-child {
  grid-column: 2 / 3;
  justify-self: center;
  max-width: 300px;
  width: 100%;
}

.calculator-card {
  border: 1px solid #ccc;
  padding: 15px;
  border-radius: 8px;
  background: #fff;
}

.calculator-card h3 {
  margin-top: 0;
}

.calculator-card label {
  display: block;
  margin-top: 8px;
  font-weight: 600;
}

.calculator-card input {
  width: 100%;
  padding: 6px 10px; /* added horizontal padding */
  margin-top: 4px;
  font-size: 1em;
  box-sizing: border-box;
}
</style>

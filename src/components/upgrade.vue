<template>
    <div class="upgrade">
        <h2> Auto-runes upgrade level {{ this.level }}</h2> <br>
        <span>{{Math.round(1 * level * Math.pow(1.05, level - 1)) }} clicks/s <button @click="upgrade()" v-if="!this.databought" :disabled="this.cookies < this.price">{{ price }} coockies</button></span>
    </div>
</template>

<script>
export default {
    props: {
        level: {
            type: Number,
            required: true,
        },
        cookies: {
            type: Number,
            required: true,
        },
        bought: {
            type: Boolean,
            default: false,
        }
    },
    data() {
        return {
            price : Math.round(50 * Math.pow(1.2, this.level - 1)),
            cook: this.cookies,
            databought: this.bought,
        }
    },
    methods: {
        upgrade() {
            if (this.cookies >= this.price) {
                this.databought = true;
                this.$emit('upgraded');
                this.$emit('update:cookies', this.cookies - this.price);
            }
        }
    }
}
</script>

<style scoped>
    .upgrade {
        background: #fff;
        padding: 20px;
        border-radius: 12px;
        box-shadow: 0 4px 10px rgba(253, 160, 133, 0.25);
        margin: 15px 0;
        color: #ecf0f1;
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }
    .upgrade h2 {
        color: #e67e22;
        font-weight: 700;
        margin-bottom: 10px;
    }

    .upgrade span {
        background-color: #ff9a3d;
        color: white;
        display: flex;
        padding: 0.3rem 0.8rem;
        border-radius: 20px;
        align-items: center;
        justify-content: space-between;
        font-size: 1.1em;
        margin-left: 0.5rem;
        font-weight: 700;
        transition: background-color 0.3s ease;
        user-select: none;
    }

    .upgrade button {
        background: linear-gradient(135deg, #f39c12, #d35400);
        border: none;
        color: white;
        padding: 8px 16px;
        border-radius: 25px;
        cursor: pointer;
        font-weight: 600;
        transition: background 0.3s ease, transform 0.2s ease;
    }

    .upgrade button:hover {
        background: linear-gradient(135deg, #d35400, #f39c12);
        transform: scale(1.05);
    }

    .upgrade button:active {
        background: linear-gradient(135deg, #c0392b, #e74c3c);
        transform: scale(0.95);
    }

    .upgrade button:disabled {
        background: #ccc;
        cursor: not-allowed;
        box-shadow: none;
        transform: none;
    }
</style>
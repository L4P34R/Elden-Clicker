<template>
  <div class="main-page">
    <header>
        <img src="@/assets/elden-ring.png" alt="Elden Ring Logo" style="height: 60px; vertical-align: middle; margin-right: 10px;">
        <div>
            <h1>Elden Clicker</h1>
        </div>
        <div class = "user-info">
            <span v-if="connected">
                <span class="username">{{ this.name || "Connection error" }}</span>
                <p>
                    <button @click="disconnect">Disconnect</button>
                </p>
            </span>
            <span v-else>
                <p>
                    <button @click="connect">Connect</button>
                </p>
            </span>
        </div>
    </header>
    <main>
        <section class = "left">
            <div class = "click" @click="click">
                click me!
            </div>
            <div class = "stats" v-if="connected">
                <p>Runes: {{ this.cookies || 0 }}</p>
                <p>Runes per clicks: {{ Math.round(Math.pow(1.5, this.cpc)) || 1 }}</p>
                <p>Runes per second: {{ realcps || 0 }}</p>
            </div>
        </section>
        <section class = "right">
            <p v-if="!connected">Please connect to see the shop</p>
            <div v-else>
                <h2>Shop</h2>
                <p>Runes per click upgrade (x{{this.cpc + 1 }}) <button @click="increaseCpc" :disabled="this.cookies < this.cost"> {{this.cost}} </button></p>
                <div v-for="level in (cps + 1)" :key="level">
                    <upgrade :level="level" :cookies="this.cookies" :bought="level <= cps" @upgraded="upgradeCps()" @update:cookies="updateCookies($event)"/>
                </div>
            </div>
        </section>
        <section class="leaderboard">
          <h2>Leaderboard</h2>
          <ul>
            <li v-for="(user, index) in leaderboard" :key="user.name">
              {{ index + 1 }}. {{ user.name }} - {{ user.cookies }} runes
            </li>
          </ul>
        </section>
    </main>
  </div>
</template>

<script>
import upgrade from './upgrade.vue';

export default {
    components: {
        upgrade
    },
    data() {
        return {
            connected: false,
            name: null,
            cookies : 0,
            cpc: 0,
            cps: 0,
            realcps: 0,
            refreshKey: 0,
            cost: 0,
        }
    },
    computed: {
      leaderboard() {
        this.refreshKey;
        const users = [];
        for (let i = 0; i < localStorage.length; i++) {
          const key = localStorage.key(i);
          try {
            const userData = JSON.parse(localStorage.getItem(key));
            if (userData && typeof userData.cookies === 'number') {
              users.push({ name: key, cookies: userData.cookies });
            }
          } catch (e) {
            // ignore non-JSON or invalid entries
          }
        }
        return users.sort((a, b) => b.cookies - a.cookies);
      }
    },
    watch: {
      cookies() {
        this.refreshKey++;
      },
      cpc() {
        this.refreshKey++;
      }
    },
    mounted() {
        this.startAutoCookies();
    },
    methods: {
        connect() {
            var name = prompt("Enter your name:");
            if (name) {
                name = name.toLowerCase().replace(/\s+/g, '-');
                this.name = name
                if (!localStorage.getItem(name) ){
                    if (confirm("No such user, would you like to create an account?")) {
                        var pwd = prompt("Enter your password:");
                        if (pwd) {
                            localStorage.setItem(name, JSON.stringify({password: pwd, cookies: 0, cpc: 1, cps: 0}));
                            this.name = name;
                            this.connected = true;
                            this.cost = Math.max(Math.round(20 * Math.pow(1.15, user.cpc - 1)), 10)
                            console.log("name is :",this.name, name);
                        } else {
                            alert("You must enter a password to create an account");
                            this.name = null;
                            this.connect();
                        }
                    } else {
                        this.name = null;
                        this.connect();
                    }
                } else {
                    var pwd = prompt("Enter your password:");
                    if (pwd) {
                        const user = JSON.parse(localStorage.getItem(name));
                        if (pwd === user.password){
                            this.connected = true;
                            this.name = name;
                            this.cost = Math.max(Math.round(20 * Math.pow(1.15, user.cpc - 1)), 10);
                            console.log(localStorage.getItem(this.name));
                        } else {
                            alert("Wrong password");
                            this.name = null;
                            this.connect();
                        }
                    }
                }
            }
            if(this.connected){
                this.cookies = this.getCookies();
                this.cpc = this.getCpc();
                this.cps = this.getCps();
            }
        },
        disconnect() {
            this.connected = false;
            this.name = null;
        },
        click() {
            if(this.connected){
                let user = JSON.parse(localStorage.getItem(this.name));
                const cpcValue = Math.round(Math.pow(1.5, this.cpc));
                user.cookies += cpcValue;
                localStorage.setItem(this.name, JSON.stringify(user));
                this.cookies = user.cookies;
                console.log(this.cookies);
            }
        },
        getCookies() {
            if (this.connected) {
                let user = JSON.parse(localStorage.getItem(this.name));
                return user.cookies || 0;
            }
            return 0;
        },
        getCpc() {
            if (this.connected) {
                let user = JSON.parse(localStorage.getItem(this.name));
                return user.cpc || 1;
            }
            return 1;
        },
        getCps() {
            if (this.connected) {
                let user = JSON.parse(localStorage.getItem(this.name));
                return user.cps || 0;
            }
            return 0;
        },
        increaseCpc() {
            if (this.connected) {
                let user = JSON.parse(localStorage.getItem(this.name));
                let cost = Math.max(Math.round(20 * Math.pow(1.7, user.cpc - 1)), 10);
                this.cost = cost;
                if (user.cookies >= cost) {
                    user.cookies -= cost;
                    user.cpc += 1;
                    localStorage.setItem(this.name, JSON.stringify(user));
                    this.cookies = user.cookies;
                    this.cpc = user.cpc;
                    cost = Math.max(Math.round(20 * Math.pow(1.7, user.cpc - 1)), 10);
                    this.cost = cost;
                } else {
                    alert("Not enough cookies to upgrade CPC.");
                }
            }
        },
        startAutoCookies() {
            setInterval(() => {
            if (this.connected) {
                let user = JSON.parse(localStorage.getItem(this.name));
                var cps = 0
                for (let i = 0; i <= user.cps; i++) {
                    cps += Math.round(1 * i * Math.pow(1.05, i - 1));
                }
                user.cookies += cps;
                this.realcps = cps;
                this.cookies = user.cookies;
                localStorage.setItem(this.name, JSON.stringify(user));
            }
            }, 1000);
        },
        upgradeCps() {
            if (this.connected) {
                this.cps += 1;
                let user = JSON.parse(localStorage.getItem(this.name));
                user.cps = this.cps;
                localStorage.setItem(this.name, JSON.stringify(user));
            }
        },
        updateCookies(newCookies) {
            if (this.connected) {
                let user = JSON.parse(localStorage.getItem(this.name));
                user.cookies = newCookies;
                localStorage.setItem(this.name, JSON.stringify(user));
                this.cookies = newCookies;
            }
        },
    }
}
</script>

<style scoped>


/* Container */
.main-page {
  max-width: 900px;
  margin: 2rem auto;
  padding: 1rem;
}

/* Header styling */
header {
  background: #ff9a3d;
  color: white;
  border-radius: 12px;
  padding: 1rem 2rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  box-shadow: 0 4px 8px rgba(255, 154, 61, 0.4);
  margin-bottom: 2rem;
}

header h1 {
  margin: 0;
  font-weight: 700;
  font-size: 2rem;
  color: #fff;
  text-align: center;
  flex: 1;
}

.user-info {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

/* Buttons in header */
header button {
  background-color: #fff;
  color: #ff9a3d;
  border: none;
  padding: 0.5rem 1.2rem;
  border-radius: 25px;
  font-weight: 600;
  cursor: pointer;
  transition: background-color 0.3s ease, color 0.3s ease;
  box-shadow: 0 2px 6px rgba(255,154,61,0.4);
}

header button:hover {
  background-color: #ff7a00;
  color: #fff;
  box-shadow: 0 4px 12px rgba(255,122,0,0.6);
}

/* Username styling */
.username {
  font-weight: bold;
  font-size: 1.1rem;
  color: #fff;
  background-color: rgba(0,0,0,0.2);
  padding: 0.2rem 0.6rem;
  border-radius: 8px;
  margin-right: 1rem;
}

/* Layout for main sections */
main {
  display: flex;
  gap: 2rem;
  flex-wrap: wrap;
  justify-content: center;
}

/* Left and right sections */
.left, .right {
    max-height: 70vh;
  background: #fff3e6;
  border-radius: 12px;
  box-shadow: 0 6px 12px rgba(253, 160, 133, 0.3);
  padding: 1.5rem;
  flex: 1 1 300px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* Click button styling */
.click {
  background: linear-gradient(145deg, #ffb347, #ffcc33);
  color: #fff;
  font-size: 2rem;
  font-weight: 700;
  padding: 1.5rem 3rem;
  border-radius: 50px;
  box-shadow: 0 8px 15px rgba(255, 179, 71, 0.6);
  cursor: pointer;
  user-select: none;
  transition: all 0.2s ease;
  text-align: center;
  margin-bottom: 1.5rem;
  width: 100%;
  max-width: 320px;
}

.click:hover {
  background: linear-gradient(145deg, #ffcc33, #ffb347);
  box-shadow: 0 10px 20px rgba(255, 204, 51, 0.8);
  transform: translateY(-3px);
}

.click:active {
  background: #ff9a3d;
  box-shadow: 0 4px 8px rgba(255, 154, 61, 0.8);
  transform: translateY(1px);
}

/* Stats card */
.stats {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 4px 10px rgba(253, 160, 133, 0.25);
  padding: 1rem 1.5rem;
  width: 100%;
  max-width: 320px;
  text-align: center;
  font-weight: 600;
  color: #444;
}

/* Right section shop styling */
.right {
  overflow-y: scroll;
}

.right h2 {
  margin-top: 0;
  color: #ff7a00;
  font-weight: 700;
  text-align: center;
  margin-bottom: 1rem;
}

.right p {
  font-weight: 600;
  font-size: 1.1rem;
  color: #5a3e1b;
  text-align: center;
}

.right button {
  background-color: #ff9a3d;
  color: white;
  padding: 0.3rem 0.8rem;
  border-radius: 20px;
  cursor: pointer;
  margin-left: 0.5rem;
  font-weight: 700;
  transition: background-color 0.3s ease;
  user-select: none;
}

.right button:hover {
  background-color: #ff7a00;
}

.right button:disabled {
  background: #ccc;
  color: #777;
  cursor: not-allowed;
  box-shadow: inset 0 2px 4px rgba(0,0,0,0.2);
  transform: none;
  opacity: 0.7;
}

/* Leaderboard styling */
.leaderboard {
  background: #fff3e6;
  border-radius: 12px;
  box-shadow: 0 6px 12px rgba(253, 160, 133, 0.3);
  padding: 1.5rem 2rem;
  width: 100%;
  max-width: 900px;
  margin-top: 2rem;
}

.leaderboard h2 {
  margin-top: 0;
  color: #ff7a00;
  font-weight: 700;
  text-align: center;
  margin-bottom: 1rem;
}

.leaderboard ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.leaderboard li {
  background: #fff;
  border-radius: 8px;
  padding: 0.75rem 1rem;
  margin-bottom: 0.5rem;
  box-shadow: 0 2px 6px rgba(253, 160, 133, 0.2);
  font-weight: 600;
  color: #5a3e1b;
  display: flex;
  justify-content: space-between;
}

/* Responsive adjustments */
@media (max-width: 768px) {
  main {
    flex-direction: column;
    align-items: center;
  }
  section.left, section.right {
    max-width: 100%;
  }
  .leaderboard {
    max-width: 100%;
  }
}
</style>
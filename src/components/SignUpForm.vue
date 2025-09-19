<template>
    <form @submit.prevent="handleSubmit">
        <h1 class="heading">Create An Account</h1>

        <label>Email: </label>
        <input type="email" required autofocus v-model="email" />

        <label>Password: </label>
        <input type="password" required v-model="password" />
        <p v-if="passwordErr" class="error">{{ passwordErr }}</p>

        <label>Role: </label>
        <select v-model="role">
            <option value="developer">web developer</option>
            <option value="designer">web designer</option>
        </select>

        <label>Skills:</label>
        <input type="text" v-model="tempSkill" @keyup.alt="addSkill" />
        <div
            v-for="skill in skills"
            :key="skill"
            class="pill"
            @click="deleteSkill(skill)"
        >
            {{ skill }}
        </div>

        <div class="terms">
            <input type="checkbox" required v-model="terms" />
            <label>Accept terms & conditions</label>
        </div>

        <div class="submit">
            <button>create an account</button>
        </div>
    </form>
</template>

<script>
export default {
    data() {
        return {
            email: "",
            password: "",
            role: "designer",
            terms: false,
            tempSkill: "",
            skills: [],
            passwordErr: "",
        }
    },
    methods: {
        addSkill(e) {
            if (e.key === "," && this.tempSkill) {
                if (!this.skills.includes(this.tempSkill)) {
                    this.skills.push(this.tempSkill)
                }
                this.tempSkill = ""
            }
        },

        deleteSkill(skill) {
            this.skills = this.skills.filter((s) => s !== skill)
        },

        handleSubmit() {
            console.log("submitted form")
            // validate password
            this.passwordErr =
                this.password.length > 5
                    ? ""
                    : "password must be at least 6 characters"
            if (!this.passwordErr) {
                console.log(this.email)
                console.log(this.password)
                console.log(this.role)
                console.log(this.skills)
                console.log(this.terms)
            }
        },
    },
}
</script>

<style>
form {
    max-width: 420px;
    margin: 39px auto;
    background: white;
    text-align: left;
    padding: 40px;
    border-radius: 10px;
}

.heading {
    color: #0faf87;
    text-align: center;
    font-size: 28px;
    opacity: 0.9;
}

label {
    color: #7b7b7b;
    display: inline-block;
    margin: 25px 0 15px;
    font-size: 0.6em;
    text-transform: uppercase;
    letter-spacing: 1px;
    font-weight: bold;
}

input,
select {
    display: block;
    padding: 10px 6px;
    width: 100%;
    box-sizing: border-box;
    border: none;
    border-bottom: 1px solid #7b7b7b;
    color: #555;
}


input[type="checkbox"] {
    display: inline-block;
    width: 16px;
    margin: 0 10px 0 0;
    position: relative;
    top: 2px;
    cursor: pointer;
}

.pill {
    display: inline-block;
    margin: 20px 10px 0 0;
    padding: 6px 12px;
    background: #eee;
    border-radius: 20px;
    font-size: 12px;
    letter-spacing: 1px;
    font-weight: bold;
    color: #777;
    cursor: pointer;
}

button {
    background-color: #0faf87;
    border: 0;
    padding: 10px 20px;
    margin-top: 20px;
    color: white;
    border-radius: 20px;
    cursor: pointer;
    width: 100%;
}

button:hover {
    opacity: 0.9;
    transition: all;
    transition-duration: 0.3s;
}

.submit {
    text-align: center;
}

.error {
    color: red;
    font-size: 10px;
}
</style>

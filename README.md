# skibidiware

const { Client, GatewayIntentBits, REST, Routes } = require('discord.js');
const express = require('express');
const app = express();
app.use(express.json());

const client = new Client({ intents: [GatewayIntentBits.Guilds] });
const TOKEN = process.env.DISCORD_TOKEN;
const CLIENT_ID = 'YOUR_CLIENT_ID'; // Replace with your Bot's Client ID

// Slash Command Registration
const commands = [
    { name: 'kick', description: 'Kick a player', options: [{ name: 'user', type: 3, description: 'Player name', required: true }] },
    { name: 'serverinfo', description: 'Get game stats' }
];

// Handle Commands
client.on('interactionCreate', async interaction => {
    if (!interaction.isChatInputCommand()) return;
    if (interaction.commandName === 'kick') {
        // Logic to send kick command back to Roblox via a status endpoint
        await interaction.reply('Kick command sent to server.');
    }
});

// Express Endpoint for Roblox Logs
app.post('/log', (req, res) => {
    const { message } = req.body;
    const channel = client.channels.cache.get('YOUR_CHANNEL_ID');
    channel.send(`[Game Log]: ${message}`);
    res.sendStatus(200);
});

app.listen(3000, () => console.log('Bot Web Server running on port 3000'));
client.login(TOKEN);

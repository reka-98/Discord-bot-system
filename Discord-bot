// ╔══════════════════════════════════════════════════╗
// ║    Bot Programmed And Developed By Ciminal Team  ║
// ╚══════════════════════════════════════════════════╝

// ─── Express / Keep-Alive ────────────────────────────────────────────────────

const express = require('express');
const keep_alive = require('./keep_alive.js');

const app = express();

app.get('/', (req, res) => res.send('Discord Bot'));

app.listen(3000, () => console.log('Keep-alive server running on port 3000'));

app.post('/uptime_devtools', (req, res) => {
  console.log('Uptime ping received');
  res.send({ msg: 'done uptime', access: 'by_devtools' });
});

// ─── Discord.js Imports ──────────────────────────────────────────────────────

const {
  Intents, Client, Collection, MessageEmbed, WebhookClient,
  MessageButton, MessageActionRow, MessageSelectMenu,
  MessageAttachment, TextInputComponent, Modal
} = require('discord.js');

const Discord = require('discord.js');
const ms      = require('ms');
const fs      = require('node:fs');
const { REST }   = require('@discordjs/rest');
const { Routes } = require('discord-api-types/v9');
const config  = require('./config.json');
const db      = require('pro.db');

// ─── Client Setup ────────────────────────────────────────────────────────────

const client = new Client({
  intents: [
    Intents.FLAGS.GUILDS,
    Intents.FLAGS.GUILD_MESSAGES,
    Intents.FLAGS.GUILD_MEMBERS,
    Intents.FLAGS.GUILD_MESSAGE_REACTIONS,
    Intents.FLAGS.GUILD_VOICE_STATES,
    Intents.FLAGS.GUILD_PRESENCES,
  ],
  partials: ['REACTION', 'MESSAGE', 'CHANNEL'],
}).setMaxListeners(0);

module.exports = client;
client.config = config;

// ─── Constants ───────────────────────────────────────────────────────────────

const prefix = '+';

const line = 'YOUR_LINE_IMAGE_URL';

// Channel IDs
const welcomerooom       = 'WELCOME_CHANNEL_ID';
const link               = 'YOUR_SERVER_INVITE_LINK';
const feedback           = 'FEEDBACK_CHANNEL_ID';
const autolinerooms      = ['AUTO_LINE_CHANNEL_ID_1', 'AUTO_LINE_CHANNEL_ID_2', 'AUTO_LINE_CHANNEL_ID_3'];
const ordercategory      = 'ORDER_CATEGORY_ID';
const applyteam          = 'APPLY_TEAM_CHANNEL_ID';
const testerrole         = 'TESTER_ROLE_ID';
const taxchannel         = 'TAX_CHANNEL_ID';
const upgraderoom        = 'UPGRADE_CHANNEL_ID';
const welcomesellerroom  = 'WELCOME_SELLER_CHANNEL_ID';
const feedbackroom       = 'FEEDBACK_POINTS_CHANNEL_ID';
const offersroom         = 'OFFERS_POINTS_CHANNEL_ID';
const logroom            = 'LOG_CHANNEL_ID';
const logroom1           = 'LOG_CHANNEL_ID';
const logroom2           = 'LOG_CHANNEL_ID_2';
const logroom3           = 'LOG_CHANNEL_ID';
const logroom4           = 'LOG_CHANNEL_ID';
const logroom5           = 'LOG_CHANNEL_ID';
const logroom6           = 'LOG_CHANNEL_ID';
const logroom7           = 'LOG_CHANNEL_ID';
const logroom8           = 'LOG_CHANNEL_ID';

let sugchannel      = 'SUGGESTION_CHANNEL_ID';
let team            = 'TEAM_ROLE_OR_CHANNEL_ID';
let offerroom       = 'OFFER_ROOM_CHANNEL_ID';
let supportt        = 'SUPPORT_CHANNEL_ID';
let support         = 'SUPPORT_ROLE_OR_CHANNEL_ID';
let supportcategory = 'SUPPORT_CATEGORY_ID';
let order           = 'ORDER_CHANNEL_ID';
let applycategory   = 'APPLY_CATEGORY_ID';
let rulest          = 'RULES_CHANNEL_ID';
let newst           = 'NEWS_CHANNEL_ID';
let adsprice        = 'ADS_PRICE_CHANNEL_ID';
let pricet          = 'PRICE_CHANNEL_ID';

// Role IDs
const VClientRole = 'CLIENT_ROLE_ID';
const VTeamRole   = 'TEAM_ROLE_ID';
const teamrole    = 'SELLER_TEAM_ROLE_ID';
const teamrole1   = 'SELLER_TEAM_ROLE_ID';
const teamrole2   = 'MODERATOR_TEAM_ROLE_ID';
const teamrole3   = 'SELLER_TEAM_ROLE_ID';
const teamrole4   = 'SELLER_TEAM_ROLE_ID';
const teamrole5   = 'SELLER_TEAM_ROLE_ID';

let boost_channel = 'BOOST_CHANNEL_ID';
let color         = 'YELLOW';

// Owner IDs
const owner = ['OWNER_ID_1', 'OWNER_ID_2'];

// Blacklisted words
const blacklistWords = [
  'نترو','اكونتات','بوتات','كرديت','نيترو','ديس','كريديت','ديسكورد','ديس','سوشيال',
  'بيتكوين','btc','حسابات','متوفر','بيع','سيرفر','سيرفرات','توكنات','توكن','تفعيل',
  'بوستات','بوست','فيزا','هكر','سعر','عرض','تيك توك','انستا','نتفلكس','نتفليكس',
  'سبوتيفاي','فيسبوك','يوتيوب','تويتر','تيلجرام','ستيم','شدات','يوسي','روبلوكس',
  'Watch it','شاهد','فوت','فوتات','بايبال','اكس بوكس','ماين كرافت','كروت','ديزاين',
  'فايكينج','انشارتد','فايكنج','كسمك','كسمين امك','كسمينك','ياخول','يا خول','يمعرص',
  'يعرص','يامتناك','يا متناك','يشرموط','ياشرموط','يا شرموط','يكسمك','احا','خول',
];

// ─── Error Handling ──────────────────────────────────────────────────────────

process.on('unhandledRejection', error => console.log(error));

// ─── Ready Event ─────────────────────────────────────────────────────────────

client.on('ready', async () => {
  console.log('================');
  console.log('');
  console.log(`Bot Name    : ${client.user.username}`);
  console.log(`Bot Tag     : ${client.user.tag}`);
  console.log(`Bot ID      : ${client.user.id}`);
  console.log(`Servers     : ${client.guilds.cache.size}`);
  console.log(`Users       : ${client.guilds.cache.reduce((a, b) => a + b.memberCount, 0).toLocaleString()}`);
  console.log('');
  console.log('================');

  // Rotating status
  const statuses = [prefix + 'help', 'Discord Bot'];
  setInterval(() => {
    const pick = statuses[Math.floor(Math.random() * statuses.length)];
    client.user.setActivity(pick, { type: 'PLAYING' });
  }, 5000);

  // Auto-join voice channel
  const targetGuild = client.guilds.cache.get('VOICE_GUILD_ID');
  if (targetGuild) {
    const targetChannel = targetGuild.channels.cache.get('VOICE_CHANNEL_ID');
    if (targetChannel) {
      const { joinVoiceChannel } = require('@discordjs/voice');
      joinVoiceChannel({
        channelId: targetChannel.id,
        guildId: targetGuild.id,
        adapterCreator: targetGuild.voiceAdapterCreator,
      });
    }
  }
});

// ─── Blacklist Filter ────────────────────────────────────────────────────────

client.on('messageCreate', message => {
  if (message.author.bot || message.member?.permissions.has('ADMINISTRATOR')) return;

  const words = message.content.split(' ');
  for (const word of words) {
    if (blacklistWords.includes(word)) {
      message.delete().catch(() => {});
      message.author.send('Your message was removed.').catch(() => {});
      return;
    }
  }
});

// ─── +help ───────────────────────────────────────────────────────────────────

client.on('messageCreate', message => {
  if (message.author.bot) return;
  if (message.content.trim().toLowerCase() !== prefix + 'help') return;
  const embed = new MessageEmbed()
    .setTitle('**Help Menu**')
    .setColor(color)
    .setImage(line)
    .setThumbnail(message.guild.iconURL())
    .setDescription(`**
> Hey ${message.author}

> I work for ${message.guild.name}

> Select a category below to view commands.**`);

  const row = new MessageActionRow().addComponents(
    new MessageSelectMenu()
      .setCustomId('commands')
      .setPlaceholder('Select A Category')
      .addOptions([
        { label: 'Owners Cmds', value: 'Owners', description: 'Commands For Owners', emoji: '👑' },
        { label: 'Public Cmds', value: 'Public', description: 'Commands For Public', emoji: '🌍' },
        { label: 'Admins Cmds', value: 'Admins', description: 'Commands For Admins', emoji: '✨' },
        { label: 'Store Cmds',  value: 'Store',  description: 'Commands For Store',  emoji: '🎁' },
      ]),
  );

  message.channel.send({ embeds: [embed], components: [row] });
});

// Help menu select interaction
client.on('interactionCreate', async interaction => {
  if (!interaction.isSelectMenu()) return;

  const category = interaction.values[0];

  if (category === 'Owners') {
    const embed = new MessageEmbed()
      .setTitle('**Owners Cmds**')
      .setColor(color)
      .setImage(line)
      .setThumbnail(interaction.guild.iconURL())
      .setDescription(`**
> ${prefix}setactivity \` To Change Activity Bot \`

> ${prefix}setprefix \` To Change Prefix Bot \`

> ${prefix}setavatar \` To Change Avatar Bot \`

> ${prefix}team \` To Mention All Members In Team \`

> ${prefix}tbc \` To Send Broadcast For Team \`**`);
    return interaction.update({ embeds: [embed], components: interaction.message.components });
  }

  if (category === 'Public') {
    const embed = new MessageEmbed()
      .setTitle('**Public Cmds**')
      .setColor(color)
      .setImage(line)
      .setThumbnail(interaction.guild.iconURL())
      .setDescription(`**
> ${prefix}uptime \` To Show Uptime Bot \`

> ${prefix}link \` To Show Link Server \`

> ${prefix}avatar \` To Show Avatar Member \`

> ${prefix}avatar-server \` To Show Avatar Server \`

> ${prefix}server \` To Show Information Server \`

> ${prefix}invites \` To Show Your Invites \`

> ${prefix}dev \` To Find Out Who Made The Bot \`**`);
    return interaction.update({ embeds: [embed], components: interaction.message.components });
  }

  if (category === 'Admins') {
    const embed = new MessageEmbed()
      .setTitle('**Admin Cmds**')
      .setColor(color)
      .setImage(line)
      .setThumbnail(interaction.guild.iconURL())
      .setDescription(`**
> ${prefix}embed \` To Make Embed Message \`

> ${prefix}say \` To Make Say Message \`

> ${prefix}unbanall \` To UnBan All Member \`

> ${prefix}name \` To SetName A Member \`

> ${prefix}lock \` To Lock Channel \`

> ${prefix}unlock \` To UnLock Channel \`

> ${prefix}show \` To Show Channel \`

> ${prefix}hide \` To Hide Channel \`

> ${prefix}ban \` To Ban Member \`

> ${prefix}unban \` To UnBan Member \`

> ${prefix}mute \` To Mute Member \`

> ${prefix}unmute \` To UnMute Member \`

> ${prefix}g-role \` To Give Role To Member \`

> ${prefix}r-role \` To Remove Role To Member \`**`);
    return interaction.update({ embeds: [embed], components: interaction.message.components });
  }

  if (category === 'Store') {
    const embed = new MessageEmbed()
      .setTitle('**Store Cmds**')
      .setColor(color)
      .setImage(line)
      .setThumbnail(interaction.guild.iconURL())
      .setDescription(`**
> ${prefix}send \` To Send Msg DM To Member \`

> ${prefix}come \` To Come DM To Member \`

> ${prefix}tax \` To Show Tax A Number \`

> ${prefix}welcome-seller \` To Welcome Seller \`

> ${prefix}upgrade \` To Upgrade Seller \`

> ${prefix}font \` To Change Word For Styled Font \`

> ${prefix}tag \` To Change Seller Name \`

> ${prefix}acceptable \` To Accept Someone For Team \`

> ${prefix}rejected \` To Reject Someone For Team \`

> ${prefix}cl \` To Add role the client \`

> ${prefix}bot \` To obtain a form if you are requesting a bot \`

> ${prefix}design \` To obtain a form if you are requesting a design \`

> ${prefix}rep \` To obtain a form if you want to inform someone \`

> ${prefix}top  To Show Top 15 Users In Points

> ${prefix}points  To Show Your Points**`);
    return interaction.update({ embeds: [embed], components: interaction.message.components });
  }
});

// ─── Boost Notification ──────────────────────────────────────────────────────

client.on('guildMemberUpdate', (oldMember, newMember) => {
  if (!oldMember.premiumSince && newMember.premiumSince) {
    const channel = newMember.guild.channels.cache.get(boost_channel);
    if (channel) {
      channel.send({
        content: `**__\n> Thanks For Adding A Boost ${newMember.user} __**`,
      }).catch(() => {});
    }
  }
});

// ─── +cl (Add Client Role) ───────────────────────────────────────────────────

client.on('messageCreate', async message => {
  if (message.author.bot) return;
  if (!message.content.toLowerCase().startsWith(prefix + 'cl')) return;

  if (!(message.member.permissions.has('ADMINISTRATOR') || message.member.roles.cache.has(VTeamRole))) {
    return message.reply('> **You Don\'t Have Permission To Do That**');
  }

  const user = message.mentions.users.first();
  if (!user) return message.reply('> **Please Mention A User**');

  const member = message.guild.members.cache.get(user.id);
  if (!member) return message.reply('> **The Mentioned User Isn\'t In The Server**');

  const role = message.guild.roles.cache.get(VClientRole);
  if (!role) return;

  if (member.roles.cache.has(role.id)) {
    return message.reply('> **The Mentioned User Already Has The Role**');
  }

  try {
    await member.roles.add(role);
    message.reply(`> **Done Add Client Role To ${user.tag}**`);
  } catch (error) {
    console.error('Error adding Client role:', error);
    message.reply('Error, please try again later.');
  }
});

// ─── Welcome New Members ─────────────────────────────────────────────────────

client.on('guildMemberAdd', async member => {
  const welcomeEmbed = new MessageEmbed()
    .setAuthor({ name: member.user.username, iconURL: member.user.displayAvatarURL({ dynamic: true }) })
    .setFooter({ text: member.user.username, iconURL: member.user.displayAvatarURL({ dynamic: true }) })
    .setImage(line)
    .setThumbnail(member.user.displayAvatarURL({ dynamic: true }))
    .setTimestamp()
    .setColor(color)
    .setDescription(`**Welcome To ${member.guild.name}!

Buy Project: <#${order}>

Apply To Team: <#${applyteam}>

Support: <#${supportt}>

Enjoy!**`);

  member.guild.channels.cache.get(welcomerooom)?.send({
    content: `> **Hey** <@!${member.user.id}> **Welcome To** __${member.guild.name}__`,
    embeds: [welcomeEmbed],
  });
});

// ─── +accept / +map / +bot / +design / +reject / +ws / +rep / +med ──────────

client.on('messageCreate', async message => {
  if (message.author.bot) return;

  if (message.content === '+accept') {
    message.delete().catch(() => {});
    message.channel.send(`> You have been accepted to ${message.guild.name}
Please read:
<#${newst}>
<#${rulest}>
<#${pricet}>`);
  }

  if (message.content === '+map') {
    message.delete().catch(() => {});
    message.channel.send(`**Welcome To ${message.guild.name}**
> - **Request Order**: <#${order}>
> - **Request Ads**: <#ADS_CHANNEL_ID>
> - **Request Mediator**: <#MEDIATOR_CHANNEL_ID>
> - **Technical Support**: <#${support}>
> - **Daily Offers**: <#OFFERS_CHANNEL_ID>
> - **Daily GiveAways**: <#GIVEAWAY_CHANNEL_ID>`);
  }

  if (message.content === prefix + 'bot') {
    message.reply(`**
> Hello, Please Fill The List To Help The Developer:
> 1- Name Of The Bot
> 2- Photo Of Bot
> 3- Bot Type (system, etc.)
**`);
  }

  if (message.content === prefix + 'design') {
    message.reply(`> **Hello, Please Fill The List To Help The Designer:
> 1- Name Of Your Server And Summary
> 2- Color Of Your Design
> 3- Type Of Design (Classic, Gaming, Store, etc.)
> 4- Example Of Your Design (Optional)
> 5- Expected Delivery Time (Hours)
**`);
  }

  if (message.content === '+reject') {
    message.reply(`You were not accepted to **${message.guild.name}**. Please improve and try again.`);
  }

  if (message.content === prefix + 'ws') {
    message.delete().catch(() => {});
    message.channel.send(`> **With You __${message.author}__ From Staff Server**
> **Please Wait Seller**
> **Thank You For Your Understanding.**`);
  }

  if (message.content === prefix + 'rep') {
    message.delete().catch(() => {});
    message.channel.send({ embeds: [
      new MessageEmbed()
        .setTitle(`${message.guild.name} Team Report`)
        .setDescription(`**Fill out the form to submit a report:**\nAuthor:\nSeller Discord Name:\nSeller ID:\nIncident Details:\nEvidence:`)
        .setFooter({ text: `${message.guild.name} Requirements`, iconURL: message.guild.iconURL() })
        .setTimestamp()
        .setColor(color)
        .setThumbnail(message.guild.iconURL()),
    ]});
  }

  if (message.content === prefix + 'med') {
    message.delete().catch(() => {});
    message.channel.send({ embeds: [
      new MessageEmbed()
        .setTitle(`${message.guild.name} Team Mediator`)
        .setDescription(`**Fill out the form to request a mediator:**\nSeller ID:\nItem:\nAmount:\nTax Payer:\nNote: 5% tax applies.`)
        .setFooter({ text: `${message.guild.name} Requirements`, iconURL: message.guild.iconURL() })
        .setTimestamp()
        .setColor(color)
        .setThumbnail(message.guild.iconURL()),
    ]});
  }

  if (['link', prefix + 'link'].includes(message.content.toLowerCase())) {
    message.channel.send(`Your Invite Link: { ${link} }`);
  }

  if (message.content.toLowerCase() === 'line') {
    message.delete().catch(() => {});
    message.channel.send({ embeds: [new MessageEmbed().setColor(color).setImage(line)] });
  }

  if (message.content.toLowerCase() === 'fb') {
    message.reply(`**Thanks For Choosing ${message.guild.name}!\nYour opinion matters, please leave feedback and mention ${message.author} here: <#${feedback}>**`);
  }
});

// ─── +welcome-staff ───────────────────────────────────────────────────────────

client.on('messageCreate', message => {
  if (!message.content.startsWith(prefix + 'welcome-staff')) return;
  if (!message.member.permissions.has('MANAGE_ROLES')) return message.reply('**No Permission For Role**');

  const user = message.mentions.users.first();
  const args = message.content.split(' ').slice(2).join(' ');
  if (!user) return message.reply('**Please Mention Staff**');
  if (!args) return message.reply('**Please Mention Staff Roles**');

  client.channels.cache.get(welcomesellerroom)?.send(`> **Welcome To Our New Team Member in ${message.guild.name}**
> **Team: ${user}**
> **Roles: ${args}**
> **Please read the rules: <#${rulest}>**`);

  client.channels.cache.get(welcomesellerroom)?.send({ embeds: [new MessageEmbed().setImage(line).setColor(color)] });
  message.reply('> Done');
});

// ─── +upgrade ────────────────────────────────────────────────────────────────

client.on('messageCreate', message => {
  if (!message.content.startsWith(prefix + 'upgrade')) return;
  if (!owner.includes(message.author.id)) return message.reply('**This Command Only Owners**');
  if (!message.member.permissions.has('MANAGE_ROLES')) return message.reply('**You don\'t have permissions**');

  const user = message.mentions.members.first();
  const args = message.mentions.roles.first();
  if (!user) return message.reply('**Please Mention Seller**');
  if (!args) return message.reply('**Please Mention Roles**');

  user.roles.add(args);

  client.channels.cache.get(upgraderoom)?.send(`> **Upgrade In ${message.guild.name}**
> **Seller: ${user}**
> **Upgraded To: ${args}**`);

  client.channels.cache.get(upgraderoom)?.send({ embeds: [new MessageEmbed().setImage(line).setColor(color)] });

  const upgradedEmbed = new MessageEmbed()
    .setColor(color)
    .setTimestamp()
    .setDescription(`**Hello ${user}, You Have Reached { ${args} }!**`)
    .setFooter({ text: `Upgrade ${message.author.tag}` });

  user.send({ embeds: [upgradedEmbed] }).catch(() => {});
  message.reply('> **Done**');
});

// ─── Auto Add Client Role (Order Category) ───────────────────────────────────

client.on('messageCreate', async message => {
  if (message.author.id !== 'ORDER_BOT_ID') return;
  if (message.channel.parentId !== ordercategory) return;

  const member = message.mentions.members.first();
  if (!member || member.bot) return;

  const role = message.guild.roles.cache.get(VClientRole);
  if (!role) return;
  if (member.roles.cache.has(VClientRole)) return;

  member.roles.add(role.id)
    .then(() => message.channel.send({ content: `**Done Added Client Role To: ${member.user.username}**` }))
    .catch(error => console.error('Error adding role:', error));
});

// ─── +inrole ─────────────────────────────────────────────────────────────────

client.on('messageCreate', message => {
  if (message.author.bot) return;
  if (!message.content.startsWith(prefix + 'inrole')) return;

  const args  = message.content.split(' ').slice(1).join(' ');
  const trole = message.mentions.roles.first() || message.guild.roles.cache.find(r => r.id === args);
  if (!trole) return message.reply('**Please mention a role or provide its ID**');

  const roleMember = trole.members.map(u => `${u.id} ${u.user.tag}`).join('\n');
  message.reply({ embeds: [
    new MessageEmbed()
      .setAuthor({ name: message.author.tag, iconURL: message.author.avatarURL({ dynamic: true }) })
      .setThumbnail(message.author.avatarURL({ dynamic: true }))
      .addFields([{ name: `List of users in ${trole.name} (${trole.members.size})`, value: `**${roleMember || 'None'}**` }])
      .setColor(color)
      .setImage(line)
      .setFooter({ text: `Members in this role: ${trole.members.size}` }),
  ]});
});

// ─── +setactivity ────────────────────────────────────────────────────────────

client.on('messageCreate', message => {
  if (!message.content.toLowerCase().startsWith(prefix + 'setactivity')) return;
  if (!owner.includes(message.author.id)) return;

  const activity = message.content.split(' ').slice(1).join(' ');
  if (!activity) return message.reply('**Please provide the new activity**');

  client.user.setPresence({ activities: [{ name: activity }], status: 'online' });
  message.reply(`**Done, set bot presence to ${activity}**`);
});

// ─── +setprefix ───────────────────────────────────────────────────────────────

client.on('messageCreate', async message => {
  if (!message.content.startsWith(prefix + 'setprefix')) return;
  if (!owner.includes(message.author.id)) return message.channel.send('**Permission denied.**');

  const args = message.content.slice(1).trim().split(/ +/);
  if (!args[1]) return message.channel.send('**Please provide a new prefix.**');

  db.set('prefix', args[1]);
  const cfg = require('./config.json');
  cfg.prefix = args[1];
  fs.writeFileSync('./config.json', JSON.stringify(cfg, null, 2));
  message.channel.send(`**Prefix successfully changed to: \`${args[1]}\`**`);
});

// ─── +setavatar ───────────────────────────────────────────────────────────────

client.on('messageCreate', message => {
  if (!message.content.toLowerCase().startsWith(prefix + 'setavatar')) return;
  if (!owner.includes(message.author.id)) return;

  const avLink = message.content.substr(`${prefix}setavatar `.length);
  if (!avLink) return message.channel.send('**Incorrect link, please provide an avatar URL.**');

  client.user.setAvatar(avLink)
    .then(() => { message.delete().catch(() => {}); message.channel.send('**Bot Avatar Has Been Changed**'); })
    .catch(() => message.channel.send('**Error: Incorrect link or ratelimited. Try again later.**'));
});

// ─── Auto Feedback Reply ──────────────────────────────────────────────────────

client.on('messageCreate', async message => {
  if (message.author.bot) return;
  if (message.channel.id !== feedback) return;
  message.reply({ embeds: [
    new MessageEmbed()
      .setColor(color)
      .setDescription(`> **Thanks For Giving Us Feedback**\n\n> **We Hope You Visit ${message.guild.name} Again**`)
      .setImage(line),
  ]});
});

// ─── +send ────────────────────────────────────────────────────────────────────

client.on('messageCreate', async message => {
  if (message.author.bot) return;
  if (!message.channel.guild) return;
  if (!message.content.startsWith(prefix + 'send')) return;
  if (!message.member.permissions.has('ADMINISTRATOR')) return message.reply("**You don't have permissions**");

  const id   = message.content.split(' ')[1];
  const user = message.mentions.members.first() || message.guild.members.cache.get(id);
  const text = message.content.split(' ').slice(2).join(' ');

  if (!user) return message.channel.send('**Please mention a member or provide their ID**');
  if (!text) return message.channel.send('**Please include a message**');
  if (user.user.bot || user.id === message.author.id) return message.channel.send('**You cannot send a message to a bot or yourself**');

  const attach = message.attachments.first();
  if (attach) {
    user.send({ content: text, files: [attach] })
      .then(() => message.channel.send('**Done, message sent**'))
      .catch(() => message.channel.send("**Can't send a message to this user**"));
  } else {
    user.send(text)
      .then(() => message.channel.send('> **Done**'))
      .catch(() => message.channel.send("**Can't send a message to this user**"));
  }
});

// ─── +unbanall ────────────────────────────────────────────────────────────────

client.on('messageCreate', async message => {
  if (!message.content.startsWith(prefix + 'unbanall')) return;
  if (!message.member.permissions.has('BAN_MEMBERS')) return message.reply("You don't have permissions");

  const bans = await message.guild.bans.fetch();
  bans.forEach(ban => message.guild.members.unban(ban.user));
  message.reply(`**${bans.size} members have been unbanned.**`);
});

// ─── +name / +tag ─────────────────────────────────────────────────────────────

client.on('messageCreate', async message => {
  if (!(message.content.toLowerCase().startsWith(prefix + 'name') || message.content.startsWith(prefix + 'tag'))) return;

  if (!message.member.permissions.has('MANAGE_NICKNAMES')) return message.reply('You do not have permission.');
  if (!message.guild.me.permissions.has('MANAGE_NICKNAMES')) return message.reply('I do not have permission.');

  const member = message.mentions.members.first() || message.guild.members.cache.get(message.content.split(' ')[1]);
  const name   = message.content.split(' ').slice(2).join(' ');

  if (!member) return message.reply('Please mention a member.');
  if (!name)   return message.reply('Please provide a nickname.');

  member.setNickname(name).catch(() => message.reply('Could not change this member nickname.'));
});

// ─── +unlock / +lock / +show / +hide ──────────────────────────────────────────

client.on('messageCreate', async message => {
  if (message.author.bot || !message.channel.guild) return;

  const everyone = message.guild.roles.cache.find(r => r.name === '@everyone');

  if (message.content.startsWith(prefix + 'unlock')) {
    if (!message.member.permissions.has('MANAGE_CHANNELS')) return message.reply({ content: '**No permission**', ephemeral: true });
    if (!message.guild.me.permissions.has('MANAGE_CHANNELS')) return message.reply({ content: '**Check my permissions**', ephemeral: true });
    message.channel.permissionOverwrites.edit(everyone, { SEND_MESSAGES: true })
      .then(() => message.reply({ content: `**<#${message.channel.id}> has been unlocked.**`, ephemeral: true })).catch(() => {});
  }

  if (message.content.startsWith(prefix + 'lock')) {
    if (!message.member.permissions.has('MANAGE_CHANNELS')) return message.reply({ content: '**No permission**', ephemeral: true });
    if (!message.guild.me.permissions.has('MANAGE_CHANNELS')) return message.reply({ content: '**Check my permissions**', ephemeral: true });
    message.channel.permissionOverwrites.edit(everyone, { SEND_MESSAGES: false })
      .then(() => message.reply({ content: `**${message.channel.name} has been locked.**`, ephemeral: true })).catch(() => {});
  }

  if (message.content.startsWith(prefix + 'show')) {
    if (!message.member.permissions.has('MANAGE_CHANNELS')) return message.reply({ content: '**No permission**', ephemeral: true });
    if (!message.guild.me.permissions.has('MANAGE_CHANNELS')) return message.reply({ content: '**Check my permissions**', ephemeral: true });
    message.channel.permissionOverwrites.edit(everyone, { VIEW_CHANNEL: true })
      .then(() => message.reply({ content: `**<#${message.channel.id}> is now visible.**`, ephemeral: true })).catch(() => {});
  }

  if (message.content.startsWith(prefix + 'hide')) {
    if (!message.member.permissions.has('MANAGE_CHANNELS')) return message.reply({ content: '**No permission**', ephemeral: true });
    if (!message.guild.me.permissions.has('MANAGE_CHANNELS')) return message.reply({ content: '**Check my permissions**', ephemeral: true });
    message.channel.permissionOverwrites.edit(everyone, { VIEW_CHANNEL: false })
      .then(() => message.reply({ content: `**<#${message.channel.id}> is now hidden.**`, ephemeral: true })).catch(() => {});
  }
});

// ─── +unban / +ban ────────────────────────────────────────────────────────────

client.on('messageCreate', async message => {
  if (message.author.bot) return;

  if (message.content.startsWith(prefix + 'unban')) {
    if (!message.member.permissions.has('BAN_MEMBERS')) return message.reply("**You don't have permissions**");
    if (!message.guild.me.permissions.has('BAN_MEMBERS')) return;

    const id = message.content.split(' ')[1];
    if (!id || isNaN(id)) return message.reply('**Please provide a valid member ID**');

    message.guild.members.unban(id)
      .then(u => message.reply(`**${u.tag} unbanned!**`))
      .catch(() => message.reply("**I can't find this member in the ban list**"));
  }

  const parts = message.content.split(' ');
  if (parts[0] === prefix + 'ban') {
    if (!message.member.permissions.has('BAN_MEMBERS')) return message.reply("**You don't have permissions**");
    if (!message.guild.me.permissions.has('BAN_MEMBERS')) return;

    const user = message.guild.members.cache.get(parts[1]) || message.mentions.members.first();
    if (!user) return message.reply('**Please mention a member or provide their ID**');

    const guildOwner = await message.guild.fetchOwner();
    if (user.roles.highest.position > message.member.roles.highest.position && message.author.id !== guildOwner.id) {
      return message.reply("**You can't ban this user**");
    }
    if (!user.bannable) return message.reply("**You can't ban this user**");

    await user.ban().catch(err => console.log(err));
    message.reply(`**${user.user.tag} banned from the server!**`);
  }
});

// ─── +server-avatar / +server / +top-server / +uptime ─────────────────────────

client.on('messageCreate', async message => {
  if (message.author.bot) return;
  if (!message.content.startsWith(prefix)) return;

  const args    = message.content.slice(prefix.length).trim().split(/ +/);
  const command = args.shift().toLowerCase();

  if (command === 'server-avatar') {
    const button = new MessageActionRow().addComponents(
      new MessageButton().setStyle('LINK').setLabel('Download Server Avatar').setURL(message.guild.iconURL({ dynamic: true, size: 4096 })),
    );
    message.reply({
      embeds: [
        new MessageEmbed()
          .setAuthor({ name: message.author.tag, iconURL: message.author.displayAvatarURL({ dynamic: true }) })
          .setFooter({ text: `Requested by ${message.author.tag}`, iconURL: message.author.displayAvatarURL({ dynamic: true }) })
          .setDescription(`[Server Avatar link](${message.guild.iconURL({ dynamic: true, size: 4096 })})`)
          .setImage(message.guild.iconURL({ dynamic: true, size: 4096 })),
      ],
      components: [button],
    });
  }

  if (command === 'server') {
    await message.guild.members.fetch();
    const members  = message.guild.members.cache;
    const channels = message.guild.channels.cache;
    const emojis   = message.guild.emojis.cache.size;
    const firstFive = message.guild.emojis.cache.map(e => e).slice(0, 5).join(' ');

    message.reply({ embeds: [
      new MessageEmbed()
        .setColor(color)
        .setImage(line)
        .setAuthor({ name: `${message.guild.name} Info`, iconURL: message.guild.iconURL({ dynamic: true }) })
        .setThumbnail(message.guild.iconURL({ dynamic: true }))
        .addFields(
          { name: 'Server ID:',      value: message.guildId, inline: true },
          { name: 'Created On:',     value: `**<t:${Math.floor(message.guild.createdTimestamp / 1000)}:R>**`, inline: true },
          { name: 'Owned by:',       value: `<@!${message.guild.ownerId}>`, inline: true },
          { name: `Members (${message.guild.memberCount}):`, value: `**${members.filter(m => ['online','idle','dnd'].includes(m.presence?.status)).size}** Online/Idle/DND\n**${members.filter(m => !['online','idle','dnd'].includes(m.presence?.status)).size}** Offline\n**${members.filter(m => m.user.bot).size}** Bots`, inline: true },
          { name: `Channels (${message.guild.channels.cache.size}):`, value: `**${channels.filter(c => c.type === 'GUILD_TEXT').size}** Text | **${channels.filter(c => c.type === 'GUILD_VOICE').size}** Voice`, inline: true },
          { name: 'Other:',          value: `Verification: **${message.guild.verificationLevel}**\nBoosts: **${message.guild.premiumSubscriptionCount}**\nRoles: **${message.guild.roles.cache.size}**`, inline: true },
          { name: `Emojis (${emojis}):`, value: `**${firstFive || 'None'}**`, inline: true },
        ),
    ]});
  }

  if (command === 'top-server') {
    const guilds = client.guilds.cache.sort((a, b) => b.memberCount - a.memberCount).first(10);
    const description = guilds.map((g, i) => `\`#${i + 1}\` | **${g.name}** -> **__${g.memberCount}__** members`).join('\n\n');
    message.channel.send({ embeds: [new MessageEmbed().setTitle('Top Guilds').setDescription(description).setColor(color)] });
  }

  if (command === 'uptime') {
    if (!message.member.permissions.has('ADMINISTRATOR')) return message.reply("**You don't have permissions**");
    const days    = Math.floor(client.uptime / 86400000);
    const hours   = Math.floor(client.uptime / 3600000) % 24;
    const minutes = Math.floor(client.uptime / 60000) % 60;
    const seconds = Math.floor(client.uptime / 1000) % 60;
    message.reply({ embeds: [
      new MessageEmbed()
        .setColor(color)
        .setImage(line)
        .setTitle('Uptime:')
        .setDescription(`**${days} days, ${hours} hours, ${minutes} minutes, ${seconds} seconds**`)
        .setThumbnail(client.user.avatarURL())
        .setTimestamp(),
    ]});
  }
});

// ─── +g-role / +r-role ────────────────────────────────────────────────────────

client.on('messageCreate', message => {
  if (!message.content.toLowerCase().startsWith(prefix + 'g-role') && !message.content.toLowerCase().startsWith(prefix + 'r-role')) return;
  if (!message.member.permissions.has('ADMINISTRATOR')) return message.reply("**You don't have permissions**");

  const theRole = message.mentions.roles.first();
  const theUser = message.mentions.members.first();
  if (!theUser) return message.reply('**Please Mention A User!**');
  if (!theRole) return message.reply('**Please Mention A Role!**');

  if (message.content.toLowerCase().startsWith(prefix + 'g-role')) {
    theUser.roles.add(theRole).then(() => message.reply('Done')).catch(e => message.reply('Error: ' + e.message));
  } else {
    theUser.roles.remove(theRole).then(() => message.reply('Done')).catch(e => message.reply('Error: ' + e.message));
  }
});

// ─── +embed / +say / +clear / +tax / +come ───────────────────────────────────

client.on('messageCreate', async message => {
  if (message.author.bot) return;

  if (message.content.startsWith(prefix + 'embed') && message.channel.guild) {
    if (!message.member.permissions.has('MANAGE_ROLES')) return message.reply('**You don\'t have permissions**');
    const text = message.content.split(' ').slice(1).join(' ');
    if (!text) return message.reply('**Please include a message**');
    message.delete().catch(() => {});
    message.channel.send({ embeds: [
      new MessageEmbed()
        .setAuthor({ name: message.guild.name, iconURL: message.guild.iconURL({ dynamic: true }) })
        .setDescription(text)
        .setThumbnail(message.guild.iconURL({ dynamic: true }))
        .setColor(color)
        .setTimestamp()
        .setImage(line),
    ]});
  }

  if (message.content.startsWith(prefix + 'say')) {
    const text = message.content.slice(prefix.length + 3).trim();
    if (!text) return;
    message.delete().catch(() => {});
    message.channel.send(text);
  }

  if (message.content.startsWith(prefix + 'clear')) {
    const amount = Number(message.content.split(' ')[1]) || 100;
    if (!message.member.permissions.has('MANAGE_MESSAGES')) return message.reply('**You don\'t have permission to use this command**');
    if (!message.guild.me.permissions.has('MANAGE_MESSAGES')) return message.reply('**Check my permissions.**');
    if (isNaN(amount) || amount > 100 || amount < 1) return message.reply('**Please provide a valid number between 1 and 100.**');
    message.delete().catch(() => {});
    let messages = await message.channel.messages.fetch({ limit: amount });
    messages = messages.filter(m => Date.now() - m.createdTimestamp <= 14 * 24 * 60 * 60000);
    message.channel.bulkDelete(messages)
      .then(() => {
        message.channel.send({ content: `\`\`\`js\n${messages.size} messages have been deleted.\`\`\`` })
          .then(msg => setTimeout(() => msg.delete().catch(() => {}), 5000)).catch(() => {});
      }).catch(err => console.log(err.message));
  }

  if (message.content.startsWith(prefix + 'tax')) {
    let raw = message.content.split(' ').slice(1).join(' ');
    if (raw.endsWith('m') || raw.endsWith('M')) raw = parseFloat(raw) * 1000000;
    else if (raw.endsWith('k') || raw.endsWith('K')) raw = parseFloat(raw) * 1000;
    else if (raw.endsWith('b') || raw.endsWith('B')) raw = parseFloat(raw) * 1000000000;

    const num  = parseInt(raw);
    const tax  = Math.floor(num * 20 / 19 + 1);
    const tax2 = Math.floor(tax - num);
    const tax3 = Math.floor(tax2 * 20 / 19 + 1);
    const tax4 = Math.floor(tax2 + tax3 + num);

    if (!num || isNaN(num) || num < 1) return message.reply('> **Error: Must be a number larger than 1**');

    const rowNormal   = new MessageActionRow().addComponents(
      new MessageButton().setCustomId('tax_mediator').setLabel('Mediator').setStyle('SUCCESS'),
    );
    const rowMediator = new MessageActionRow().addComponents(
      new MessageButton().setCustomId('tax_back').setLabel('Back').setStyle('DANGER'),
    );

    const m = await message.reply({ content: `> **Your Tax Is : __${tax}__**`, components: [rowNormal] });
    const collector = m.createMessageComponentCollector({ filter: i => i.user.id === message.author.id, time: 3600000, max: 2 });

    collector.on('collect', async i => {
      if (i.customId === 'tax_mediator') {
        await m.edit({ content: `> **Your Tax Is (with mediator): __${tax4}__**`, components: [rowMediator] });
        i.deferUpdate();
      } else if (i.customId === 'tax_back') {
        await m.edit({ content: `> **Your Tax Is : __${tax}__**`, components: [rowNormal] });
        i.deferUpdate();
      }
    });
  }

  if (message.content.startsWith(prefix + 'come')) {
    const user = message.mentions.members.first();
    if (!user) return message.reply('**I Can\'t Find This User!**');
    if (user.id === message.author.id || user.user.bot) return message.reply('**Invalid target user!**');

    user.send(`> **Sorry For The Disturbance**\n> **CHANNEL:** ${message.channel}\n> **Requested By:** ${message.member?.displayName || message.author.tag}\n> **Server Link:** { ${link} }`)
      .then(() => {
        message.reply({ embeds: [new MessageEmbed().setDescription('**Please Wait...**').setColor(color)] })
          .then(t => setTimeout(() => t.edit({ embeds: [new MessageEmbed().setDescription(`**Done Sent To ${user}**`).setColor(color)] }), 1800));
      })
      .catch(err => {
        message.reply({ embeds: [new MessageEmbed().setDescription(`**Error: ${err.message}**`).setImage(line).setColor(color)] });
      });
  }
});

// ─── Auto Tax (channel-specific) ──────────────────────────────────────────────

client.on('messageCreate', async message => {
  if (message.author.bot || !message.guild) return;
  if (message.channel.id !== taxchannel) return;

  let raw = message.content.split(' ').join(' ');
  if (raw.endsWith('m') || raw.endsWith('M')) raw = parseFloat(raw) * 1000000;
  else if (raw.endsWith('k') || raw.endsWith('K')) raw = parseFloat(raw) * 1000;
  else if (raw.endsWith('b') || raw.endsWith('B')) raw = parseFloat(raw) * 1000000000;

  const num = parseInt(raw);
  const tax = Math.floor(num * 20 / 19 + 1);
  if (!num || isNaN(num) || num < 1) return message.reply('> **Error: Must be a number larger than 1**');
  message.reply({ content: `> **Your Tax Is : __${tax}__**` });
});

// ─── Bulk Delete Ticket Channels ──────────────────────────────────────────────

function bulkDeleteChannels(prefixStr, message, label) {
  message.guild.channels.cache.forEach(channel => {
    if (channel.name.toLowerCase().startsWith(prefixStr)) {
      channel.delete().catch(err => console.error(`Error deleting ${channel.name}: ${err}`));
    }
  });
  message.reply(`**Done Delete All ${label} Tickets**`);
}

client.on('messageCreate', message => {
  if (message.author.bot) return;
  if (message.content.toLowerCase() === prefix + 'delete-closed')  return bulkDeleteChannels('closed-', message, 'Closed');
  if (message.content.toLowerCase() === prefix + 'delete-tickets') return bulkDeleteChannels('ticket-', message, 'Normal');
  if (message.content.toLowerCase() === prefix + 'bt')             return bulkDeleteChannels('by-', message, 'By User');
  if (message.content.toLowerCase() === prefix + 'delete-need')    return bulkDeleteChannels('need-', message, 'Need');
  if (message.content.toLowerCase() === prefix + 'st')             return bulkDeleteChannels('sell-', message, 'Sell');
});

// ─── +dev ─────────────────────────────────────────────────────────────────────

client.on('messageCreate', message => {
  if (message.content !== prefix + 'dev') return;

  const row = new MessageActionRow().addComponents(
    new MessageButton().setLabel('Developer').setURL('YOUR_DEVELOPER_PROFILE_URL').setStyle('LINK'),
    new MessageButton().setLabel('Support Server').setURL(link).setStyle('LINK'),
  );

  message.reply({ embeds: [{
    title: 'Bot Developer',
    description: '**For support or custom bots, use the links below.**',
    color: color,
  }], components: [row] });
});

// ─── Points System ────────────────────────────────────────────────────────────

async function getPoints(userId) {
  let data = db.get(`fawpoints_${userId}`);
  if (!data) {
    data = { userId, count: 0 };
    await db.set(`fawpoints_${userId}`, data);
  }
  return data;
}

client.on('messageCreate', async message => {
  if (message.author.bot) return;

  if (message.content === prefix + 'top') {
    const arr = [];
    message.guild.members.cache.forEach(member => {
      const pts = db.get(`fawpoints_${member.id}`);
      if (pts) arr.push({ id: member.id, points: pts.count });
    });
    arr.sort((a, b) => b.points - a.points);
    const top15 = arr.slice(0, 15);
    let topMsg = '';
    top15.forEach((entry, i) => {
      const name = message.guild.members.cache.get(entry.id)?.displayName || entry.id;
      topMsg += `${i + 1}. __${name}__ ~~${entry.points}~~\n`;
    });
    return message.channel.send({ embeds: [
      new MessageEmbed().setColor(color).setImage(line).setDescription(`Top 15 Team Points:\n${topMsg}`),
    ]});
  }

  if (message.content === prefix + 'points') {
    if (!message.member.roles.cache.has(teamrole)) return message.reply('**This Command Is For Sellers Only**');
    const pointss = db.get(`fawpoints_${message.author.id}`);
    if (!pointss) return message.reply(`You don't have any points in ${message.guild.name}.`);
    const points   = pointss.count;
    const fb       = db.get(`fawfeedback_${message.author.id}`) || 0;
    const close    = db.get(`fawclose_${message.author.id}`)    || 0;
    const offers   = db.get(`fawoffers_${message.author.id}`)   || 0;
    const pointsss = db.get(`fawpointsss_${message.author.id}`) || 0;
    const wl       = db.get(`fawwl_${message.author.id}`)       || 0;
    return message.channel.send({ embeds: [
      new MessageEmbed()
        .setColor(color)
        .setImage(line)
        .setDescription(`Points for ${message.member.displayName}:\n> Total: ${points + pointsss}\n> Close: ${close}\n> Offer: ${offers}\n> Feedback: ${fb}\n> Welcome: ${wl}`),
    ]});
  }

  if (message.content === prefix + 'r-top') {
    if (!message.member.permissions.has('ADMINISTRATOR')) return;
    db.reset();
    return message.reply({ content: '> **Done Reset Top**' });
  }

  const args = message.content.split(' ');
  if (args[0] === prefix + 'a-points' || args[0] === prefix + 'r-points') {
    if (!owner.includes(message.author.id)) return message.reply('**This Command Is Only For Owners**');
    const targetUser = message.mentions.users.first();
    const amount     = parseInt(args[2]);
    if (!targetUser || isNaN(amount)) return message.reply('**Please mention a user and provide a valid point count**');
    const add = args[0] === prefix + 'a-points';
    const data = await getPoints(targetUser.id);
    const newCount = add ? data.count + amount : data.count - amount;
    await db.set(`fawpoints_${targetUser.id}`, { userId: targetUser.id, count: newCount });
    message.guild.channels.cache.get(logroom)?.send({ embeds: [
      new MessageEmbed().setColor(color).setTitle(add ? 'Add Points' : 'Remove Points')
        .setDescription(`> Done ${add ? 'Added' : 'Removed'} ${amount} Point(s) ${add ? 'To' : 'From'} ${targetUser}`),
    ]});
    message.reply(`**Done ${add ? 'Added' : 'Removed'} ${amount} ${add ? 'To' : 'From'} ${targetUser}**`);
  }
});

// ─── +code (slash-word encoder) ───────────────────────────────────────────────

client.on('messageCreate', message => {
  if (message.author.bot) return;
  if (!message.content.startsWith(prefix + 'code')) return;

  const text = message.content.slice(prefix.length + 4).trim();
  const encoded = text.split(' ').map(word => {
    const mid = Math.floor(word.length / 2);
    return word.slice(0, mid) + '/' + word.slice(mid);
  }).join(' ');

  message.channel.send(encoded);
});

// ─── Login ────────────────────────────────────────────────────────────────────
client.login("");

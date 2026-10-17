<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Gambling &amp; Hidden Boxes</title>
</head>
<body>
  <h1>Gambling &amp; Hidden Boxes</h1>

  <h2>Overview</h2>
  <p>The Gambling feature allows players to open Standard or Premium hidden boxes from the Inventory by paying a fixed amount of coins and receiving chance-based rewards.</p>
  <p>The feature includes:</p>
  <ul>
    <li>Standard hidden box</li>
    <li>Premium hidden box</li>
    <li>Weighted reward pools</li>
    <li>Hidden-box opening animation</li>
    <li>Reward reveal</li>
    <li>Integration with the existing inventory, upgrade, and pet systems</li>
  </ul>
  <p>The player flow is:</p>
  <p><strong>Open Inventory → Press Hidden Box → Pay Fixed Coin Price → Weighted Reward Selection → Box Opening Animation → Reward Reveal → Reward Delivery</strong></p>
  <p>The gambling result is selected before the hidden-box opening animation begins. The animation only presents the predetermined result and does not perform another random roll.</p>

  <h2>Hidden Boxes in Inventory</h2>
  <p>The Gambling UI is presented as hidden boxes in the Inventory.</p>
  <p>The feature contains two box options:</p>

  <h3>Standard Hidden Box</h3>
  <p>The Standard hidden box has:</p>
  <ul>
    <li>Lower fixed coin cost</li>
    <li>A standard reward pool</li>
    <li>More common rewards</li>
  </ul>

  <h3>Premium Hidden Box</h3>
  <p>The Premium hidden box has:</p>
  <ul>
    <li>Higher fixed coin cost</li>
    <li>A separate reward pool</li>
    <li>Rarer and exclusive rewards</li>
  </ul>
  <p>The exact fixed prices and reward pools are defined as part of the Gambling configuration.</p>

  <h2>Reward System</h2>
  <p>Each box has its own reward pool. Rewards use a <strong>weight-based distribution</strong> to determine their probability.</p>
  <p>Each reward contains:</p>
  <ul>
    <li>Reward</li>
    <li>Weight</li>
    <li>Reward payload</li>
  </ul>
  <p>Higher-value or exclusive rewards can have lower weights, making them less likely to be selected.</p>
  <p>Rarity is determined by reward weights rather than item price.</p>
  <p>Item prizes use the shared weapon and consumable generators. The prize helper passes an item type and tier to the appropriate generator, and the reward reveal displays the generated item's name rather than a separately defined display name. Each item win creates a new item.</p>
  <p>Premium slot 4 contains the Regen on Kill upgrade. Winning an upgrade applies its effects through the existing upgrade level-up logic rather than only storing its name.</p>

  <h2>Purchase Flow</h2>
  <p>When the player presses a hidden box in the Inventory, the gambling system first validates whether the transaction can proceed.</p>
  <p>If the purchase is valid:</p>
  <ol>
    <li>The box's fixed coin price is deducted.</li>
    <li>The gambling system selects a reward using the configured weights.</li>
    <li>The UI plays the hidden-box opening animation.</li>
    <li>The selected reward is revealed.</li>
    <li>The reward is delivered to the player.</li>
  </ol>
  <p>The fixed box price is the only amount charged. Winning an upgrade does not charge an additional upgrade price.</p>
  <p>If the purchase cannot proceed, no coins are deducted and the box opening animation does not start. A purchase the player cannot afford also leaves their upgrades unchanged.</p>

  <h2>Hidden-Box Opening Animation</h2>
  <p>The hidden-box opening animation is a visual presentation of the gambling result.</p>
  <p>The UI should:</p>
  <ul>
    <li>Start the opening animation after a successful purchase and reward selection.</li>
    <li>Animate the hidden box opening.</li>
    <li>Reveal the selected reward when the animation finishes.</li>
  </ul>
  <p>The UI must not generate or re-roll the result during the animation. The gambling logic determines the reward first, and the hidden-box UI displays that result.</p>

  <h2>Reward Reveal</h2>
  <p>After the hidden box opens, the player is shown a reward reveal indicating what they have won.</p>
  <p>The reward reveal should clearly display:</p>
  <ul>
    <li>Reward name</li>
    <li>Reward icon or relevant visual</li>
    <li>Confirmation that the box opening has completed</li>
  </ul>
  <p>The player can then return to the Inventory.</p>

  <h2>Reward Delivery</h2>
  <p>Rewards are delivered using the existing game systems.</p>

  <h3>Items</h3>
  <p>Item rewards are added to the player's inventory and must follow the existing inventory capacity rules.</p>
  <p>Each item win creates a new item through the shared weapon or consumable generator, keeping its name and properties consistent with the corresponding starting gear and shop items. Consumable rewards retain their effects, and weapon rewards retain their weapon stats.</p>

  <h3>Upgrades</h3>
  <p>Upgrade rewards use the existing <code>UpgradeNode</code> level-up logic used by the Shop's Upgrades tab. A successful box opening that awards an upgrade calls <code>purchaseNextTier()</code> so the upgrade affects the player.</p>
  <p>Only the fixed box price is charged; the player does not pay an additional upgrade price.</p>

  <h3>Pets</h3>
  <p>Pet rewards use the existing pet management and activation path. The Gambling system does not introduce a separate pet-management system.</p>
  <p>The feature supports item, upgrade, and pet rewards through the existing game architecture.</p>

  <h2>UI Responsibilities</h2>
  <p>The Gambling UI is responsible for:</p>
  <ul>
    <li>Displaying Standard and Premium hidden boxes in the Inventory.</li>
    <li>Displaying fixed coin prices and reward information.</li>
    <li>Handling the hidden-box interaction.</li>
    <li>Starting the opening animation after a successful purchase and reward selection.</li>
    <li>Animating the hidden box opening.</li>
    <li>Revealing the predetermined reward.</li>
    <li>Refreshing relevant Inventory and Shop UI after the transaction.</li>
  </ul>
  <p>The UI does not handle:</p>
  <ul>
    <li>Random number generation.</li>
    <li>Reward probability calculation.</li>
    <li>Reward selection.</li>
    <li>Independent coin deduction.</li>
    <li>Reward inventory rules.</li>
    <li>Upgrade level-up logic.</li>
    <li>Pet activation logic.</li>
  </ul>
  <p>The feature separates the gambling logic from the hidden-box presentation.</p>

  <h2>Integration</h2>
  <p>The Gambling feature integrates with the existing:</p>
  <ul>
    <li><code>ShopComponent</code></li>
    <li><code>ShopDisplay</code></li>
    <li>Inventory UI</li>
    <li><code>InventoryComponent</code></li>
    <li>Item systems</li>
    <li>Item generators</li>
    <li><code>UpgradeNode</code> upgrades and the Shop's Upgrades tab</li>
    <li><code>PetManager</code></li>
    <li><code>PetFactory</code></li>
    <li>Existing Shop and game events</li>
  </ul>
  <p><code>createPlayer</code> creates one <code>WeaponGenerator</code> and one <code>ConsumableGenerator</code> and passes both into <code>installDefaultCatalog</code>. The item listings and both spin catalogs use these generators, keeping item definitions consistent across starting gear, shop stock, and prizes.</p>
  <p>The Gambling feature uses the existing Shop systems rather than changing the existing Items, Upgrades, Pets, or normal buy/sell behaviour.</p>

  <h2>Constraints</h2>
  <p>The implementation follows these constraints:</p>
  <ul>
    <li>The Gambling feature has two hidden-box types.</li>
    <li>Each hidden-box type has a configured fixed coin price.</li>
    <li>Inventory capacity remains five slots by default.</li>
    <li>Only one pet can be active at a time.</li>
    <li>Reward rarity is controlled through weights.</li>
    <li>Existing Shop buy/sell rules are not changed.</li>
    <li>The hidden-box animation does not perform an additional random roll.</li>
    <li>Upgrade prizes apply through the existing upgrade system without an additional upgrade charge.</li>
  </ul>

  <h2>Implementation Responsibilities</h2>
  <table>
    <thead>
      <tr>
        <th>Member</th>
        <th>Responsibility</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Khang</td>
        <td>Gambling Shop structure</td>
      </tr>
      <tr>
        <td>Brian</td>
        <td>Gambling logic and probability</td>
      </tr>
      <tr>
        <td>Tris</td>
        <td>Gambling UI and hidden-box opening animation</td>
      </tr>
    </tbody>
  </table>
  <p>The responsibilities are separated so that the gambling logic determines the result while the UI presents that result to the player.</p>

  <h2>Testing</h2>
  <p>The feature should be tested through automated tests where applicable and manual gameplay testing.</p>
  <p>Key scenarios include:</p>
  <ul>
    <li>Hidden boxes appear correctly in the Inventory.</li>
    <li>Standard and Premium hidden boxes are displayed.</li>
    <li>Correct fixed coin prices are displayed.</li>
    <li>A successful purchase deducts the fixed box price and selects a reward using the configured weights.</li>
    <li>The box opening animation starts after reward selection.</li>
    <li>The opening animation reveals the predetermined reward without another random roll.</li>
    <li>Reward reveal displays the correct result.</li>
    <li>Failed purchases do not start the opening animation.</li>
    <li>Insufficient coins do not deduct coins or change upgrades.</li>
    <li>Inventory restrictions are handled correctly.</li>
    <li>Item reward names match the generated items.</li>
    <li>Each item win creates a new item with the correct type, tier, and properties.</li>
    <li>Consumable rewards can be used, and weapon rewards function as weapons.</li>
    <li>Won upgrades apply their effects to the player.</li>
    <li>Upgrade wins deduct only the fixed box price, without an additional upgrade charge.</li>
    <li>Pet rewards follow the existing pet system.</li>
    <li>Inventory, Shop, and player state are updated after receiving a reward.</li>
  </ul>

  <h2>Out of Scope</h2>
  <p>The following are not included:</p>
  <ul>
    <li>Additional hidden-box tiers beyond Standard and Premium.</li>
    <li>A pity system.</li>
    <li>Trading exclusive gambling rewards.</li>
    <li>Changes to pet combat AI.</li>
    <li>Changes to existing Shop buy/sell rules.</li>
  </ul>
  <p>These items are explicitly outside the scope of the Gambling feature.</p>
</body>
</html>
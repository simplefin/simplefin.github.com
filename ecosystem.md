---
layout: default
---

<style>
h1 {
  margin-top: 4rem;
}
section {
    border: 1px solid lightgrey;

}
.app-list {
    display: flex;
    flex-wrap: wrap;
    gap: 1em;
    row-gap: 1em;
}
.item {
  /* max-width: 120px; */
  padding: 1em;
  display: grid;
  grid-template-areas:
    "title    " 
    "description";
  box-sizing: border-box;
  flex-basis: 48%;
  flex-shrink: 1;
  border: 1px solid lightgray;
  border-radius: 6px;
}
a.item:hover {
  text-decoration: none;
}
.item-title {
  grid-area: title;
  font-size: 1.5em;
  align-self: end;
  font-weight: 400;
  color: black;
}
.item-title img {
  max-height: 1.5em;
  object-fit: cover; object-position: 0 0;
}
.item-logo:empty {
  background-color: lightgrey;
}
.item-desc {
  grid-area: description;
  width: 100%;
  font-size: 1em;
}
@media screen and (max-width: 600px) {
  .item {
    flex-basis: 100%;
    flex-grow: 1;
    flex-shrink: initial;
  }
}
</style>

Here is some software that supports the SimpleFIN Protocol.  Being listed below does <strong>not</strong> imply that we endorse or guarantee the third party software.

To add to this list, <a href="https://github.com/simplefin/simplefin.github.com/blob/master/ecosystem.md">fork this repo</a> and submit a pull request.

<div class="app-list">

<a class="item" href="https://www.balvault.com" target="_blank">
  <div class="item-title"><img src="/img/applogos/BalVault.png" title="BalVault logo"> BalVault</div>
  <div class="item-desc">Pulls current bank, card and loan balances into a local CSV that LibreOffice Calc or Excel links to. One-time purchase, Windows — no account with us, no cloud, balances never leave your PC.</div>
</a>

<a class="item" href="https://bowbudget.com/" target="_blank">
  <div class="item-title"><img src="/img/applogos/bow-logo.png" title="Bow logo"> Bow</div>
  <div class="item-desc">Aim every dollar.</div>
</a>

<a class="item" href="https://www.budgetwithbuckets.com" target="_blank">
  <div class="item-title"><img src="/img/applogos/buckets.png" title="Bucket logo"> Buckets</div>
  <div class="item-desc">Local, private budgeting app</div>
</a>

<a class="item" href="https://apps.apple.com/us/app/strata-money/id6759932830" target="_blank">
  <div class="item-title"><img src="/img/applogos/strata_app.png" title="Strata logo"> Strata Money</div>
  <div class="item-desc">Strata shows you where your money goes and how it moves </div>
</a>

<a class="item" href="https://bridge.simplefin.org" target="_blank">
  <div class="item-title"><img src="/img/applogos/simplefin.png" title="SimpleFIN logo"> SimpleFIN Bridge</div>
  <div class="item-desc">Bridge for banks without SimpleFIN</div>
</a>

<a class="item" href="https://github.com/actualbudget/actual" target="_blank">
  <div class="item-title"><img src="/img/applogos/actual.png" title="Actual Budget logo"></div>
  <div class="item-desc">A local-first personal finance app</div>
</a>

<a class="item" href="https://skwad.app/" target="_blank">
  <div class="item-title"><img src="/img/applogos/skwad.png" title="Skwad logo"></div>
  <div class="item-desc">Track your spending using email alerts (or bank sync)</div>
</a>

<a class="item" href="https://github.com/CodeWithCJ/SparkyBudget" target="_blank">
  <div class="item-title"><img src="/img/applogos/SparkyBudget.png" title="Sparky Budget">Sparky Budget</div>
  <div class="item-desc">Simple Budgeting, Powerful Results</div>
</a>

<a class="item" href="https://zapyeti.com" target="_blank">
  <div class="item-title"><img src="/img/applogos/zapyeti.png" title="ZapYeti logo"> ZapYeti</div>
  <div class="item-desc">Debt payoff calculator and tracker</div>
</a>

<a class="item" href="https://envelopebudget.com" target="_blank">
  <div class="item-title"><img src="/img/applogos/envelopebudget.png" title="EnvelopeBudget logo"> EnvelopeBudget</div>
  <div class="item-desc">Envelope method for the digital age</div>
</a>

<a class="item" href="https://synci.io/destinations/simplefin" target="_blank">
  <div class="item-title"><img src="/img/applogos/synci.png" title="Synci logo"> Synci</div>
  <div class="item-desc">Bank, brokerage, and crypto sync for Europe and New Zealand via the SimpleFIN protocol.</div>
</a>
<a class="item" href="https://netwrth.app" target="_blank">
  <div class="item-title"><img src="/img/applogos/netwrth.png" title="netwrth"> netwrth</div>
  <div class="item-desc">Net worth, spending and bills over time, with Home Assistant cards</div>
</a>

<a class="item" href="https://rafe.dev/shmoney" target="_blank">
  <div class="item-title"><img src="/img/applogos/shmoney.png" title="shmoney logo"> Shmoney</div>
  <div class="item-desc">Local-first, private-first, personal finance app. With local LLMs.</div>
</a>

<a class="item" href="https://apps.microsoft.com/detail/9PPQGBQDDHC8" target="_blank">
  <div class="item-title">
    <img src="/img/applogos/budgetunplugged.png" title="Budget Unplugged logo">
    Budget Unplugged
  </div>
  <div class="item-desc">Local-first Windows personal finance app with optional Bank sync via SimpleFIN.</div>
</a>

<a class="item" href="https://undebt.it/bank-syncing-with-simplefin.php" target="_blank">
  <div class="item-title"><img src="/img/applogos/undebtit.png" title="Undebt.it logo"> Undebt.it</div>
  <div class="item-desc">Debt snowball payoff planner that syncs balances and payments from your bank</div>
</a>

<a class="item" href="https://docs.ai2fin.com/connectors/simplefin" target="_blank">
  <div class="item-title"><img src="/img/applogos/2fin.png" title="2Fin logo"> 2Fin</div>
  <div class="item-desc">Tax and money app for employees and sole traders: categorises your SimpleFIN transactions, flags deductions and tracks GST/VAT.</div>
</a>

<a class="item" href="https://moneymatter.app" target="_blank">
  <div class="item-title"><img src="/img/applogos/moneymatter.png" title="MoneyMatter logo"> MoneyMatter</div>
  <div class="item-desc">Open-source budget tracker you can self-host or use in the cloud</div>
</a>

<a class="item" href="https://tallymint.app" target="_blank">
  <div class="item-title"><img src="/img/applogos/tallymint.png" title="TallyMint logo"> TallyMint</div>
  <div class="item-desc">Windows personal finance app with a Quicken-style register. Your ledger stays encrypted on your PC.</div>
</a>

<a class="item" href="https://totalfigures.app" target="_blank">
  <div class="item-title"><img src="/img/applogos/totalfigures.png" title="TotalFigures logo"> TotalFigures</div>
  <div class="item-desc">Privacy-focused net worth and personal finance tracking app</div>
</a>

</div>

<script>
function shuffle(array) {
  let currentIndex = array.length;
  while (currentIndex != 0) {
    let randomIndex = Math.floor(Math.random() * currentIndex);
    currentIndex--;
    [array[currentIndex], array[randomIndex]] = [
      array[randomIndex], array[currentIndex]];
  }
}
function orderRandomly() {
  let items = Array.from(document.querySelectorAll("a.item"));
  let parent = items[0].parentNode;
  items.forEach(item => {
    parent.removeChild(item);
  })
  shuffle(items);
  items.forEach(item => {
    parent.appendChild(item);
  })
}
orderRandomly();
</script>

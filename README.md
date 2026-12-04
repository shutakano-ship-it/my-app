# my-ap<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>ドロップ率計算機</title>

<style>

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family:
        -apple-system,
        BlinkMacSystemFont,
        "Segoe UI",
        "Hiragino Kaku Gothic ProN",
        "Yu Gothic",
        Meiryo,
        sans-serif;

    background: #f3f6fa;
    color: #222;
}

header {
    background:
        linear-gradient(
            135deg,
            #4f46e5,
            #7c3aed
        );

    color: white;
    padding: 28px 16px;
    text-align: center;

    box-shadow:
        0 3px 12px rgba(0,0,0,0.15);
}

header h1 {
    margin: 0 0 8px;
    font-size: 26px;
}

header p {
    margin: 0;
    opacity: 0.9;
    font-size: 14px;
}

.container {
    max-width: 1150px;
    margin: 24px auto;
    padding: 0 16px 60px;
}

.card {
    background: white;
    border-radius: 14px;
    padding: 20px;
    margin-bottom: 18px;

    box-shadow:
        0 3px 12px rgba(0,0,0,0.07);
}

.card h2 {
    margin: 0 0 18px;

    font-size: 19px;

    border-left:
        5px solid #6366f1;

    padding-left: 10px;
}

.card h3 {
    margin-top: 22px;
    margin-bottom: 12px;
}

.grid {
    display: grid;
    grid-template-columns:
        repeat(2, 1fr);

    gap: 16px;
}

.grid-3 {
    display: grid;
    grid-template-columns:
        repeat(3, 1fr);

    gap: 16px;
}

.grid-4 {
    display: grid;
    grid-template-columns:
        repeat(4, 1fr);

    gap: 12px;
}

label {
    display: block;
    font-weight: 600;
    margin-bottom: 7px;
}

input,
select,
button {
    font: inherit;
    border-radius: 8px;
    cursor: pointer;
}

button.btn:not([class*="btn-"]) {
    background: #0f766e;
    color: #fff;
    border: none;
    padding: 11px 16px;
    font-weight: 700;
}

input[type="text"],
input[type="number"],
select {
    width: 100%;

    padding: 11px 12px;

    border:
        1px solid #d1d5db;

    border-radius: 8px;

    background: white;

    outline: none;
}

input:focus,
select:focus {
    border-color: #6366f1;

    box-shadow:
        0 0 0 3px
        rgba(99,102,241,0.12);
}

.btn {
    border: none;

    border-radius: 8px;

    padding:
        11px 16px;

    cursor: pointer;

    font-weight: 700;

    transition: 0.15s;
}

.btn:hover {
    transform:
        translateY(-1px);

    filter:
        brightness(0.97);
}

.btn-primary {
    background: #0f766e;
    color: white;
}

.btn-success {
    background: #2563eb;
    color: white;
}

.btn-danger {
    background: #64748b;
    color: white;
}

.btn-secondary {
    background: #e2e8f0;
    color: #334155;
}

.btn-purple {
    background: #334155;
    color: white;
}

.counter {
    display: flex;

    align-items: center;

    gap: 10px;
}

.counter button {
    width: 48px;
    height: 48px;

    border: none;

    border-radius: 10px;

    background: #0f766e;
    color: white;

    font-size: 25px;

    cursor: pointer;

    font-weight: bold;
}

.counter input {
    text-align: center;

    font-size: 20px;

    font-weight: bold;

    height: 48px;
}

.result-grid {
    display: grid;

    grid-template-columns:
        repeat(2, 1fr);

    gap: 12px;
}

.result {
    background: #f8fafc;

    border:
        1px solid #e5e7eb;

    border-radius: 10px;

    padding: 15px;
}

.result .title {
    color: #64748b;

    font-size: 13px;

    margin-bottom: 5px;
}

.result .value {
    font-size: 22px;

    font-weight: 800;

    color: #312e81;
}

.highlight {
    background:
        linear-gradient(
            135deg,
            #eef2ff,
            #f5f3ff
        );

    border:
        1px solid #c7d2fe;
}

.highlight .value {
    color: #4f46e5;

    font-size: 27px;
}

/* =========================
   二項分布
========================= */

.distribution-list {
    display: grid;

    gap: 8px;

    margin-top: 15px;
}

.distribution-row {
    display: grid;

    grid-template-columns:
        70px 1fr 100px;

    gap: 10px;

    align-items: center;
}

.distribution-label {
    font-weight: 700;

    text-align: right;
}

.bar-container {
    height: 25px;

    background: #eef2f7;

    border-radius: 6px;

    overflow: hidden;
}

.bar {
    height: 100%;

    background:
        linear-gradient(
            90deg,
            #6366f1,
            #8b5cf6
        );

    border-radius: 6px;

    transition:
        width 0.25s ease;
}

.distribution-percent {
    text-align: right;

    font-weight: 700;

    color: #4f46e5;
}

/* =========================
   アイテム
========================= */

.item-list {
    display: grid;

    gap: 10px;
}

.item {
    display: flex;

    align-items: center;

    justify-content: space-between;

    gap: 12px;

    padding: 13px;

    border:
        1px solid #e5e7eb;

    border-radius: 10px;

    background: #fafafa;
}

.item.active {
    border-color: #6366f1;

    background: #eef2ff;
}

.item-info {
    cursor: pointer;

    flex: 1;
}

.item-name {
    font-weight: 800;
}

.item-rate {
    color: #64748b;

    font-size: 13px;

    margin-top: 3px;
}

.item-actions {
    display: flex;

    gap: 6px;
}

.small-btn {
    border: none;

    border-radius: 7px;

    padding: 7px 10px;

    cursor: pointer;

    font-size: 12px;

    font-weight: bold;
}

.empty {
    text-align: center;

    padding: 25px;

    color: #94a3b8;
}

.notice {
    background: #fffbeb;

    border:
        1px solid #fde68a;

    color: #92400e;

    padding: 12px;

    border-radius: 9px;

    font-size: 13px;

    line-height: 1.6;

    margin-top: 12px;
}

.success-message {
    color: #047857;

    font-weight: bold;

    min-height: 20px;
}

.error-message {
    color: #b91c1c;

    font-weight: bold;
}

.flex {
    display: flex;

    gap: 10px;

    align-items: center;

    flex-wrap: wrap;
}

.target-summary {
    margin-top: 15px;

    background: #eef2ff;

    border:
        1px solid #c7d2fe;

    border-radius: 10px;

    padding: 15px;
}

.target-summary strong {
    color: #4338ca;

    font-size: 20px;
}

table {
    width: 100%;

    border-collapse: collapse;
}

th,
td {
    padding: 11px 9px;

    border-bottom:
        1px solid #e5e7eb;

    text-align: center;
}

th {
    background: #f8fafc;

    font-size: 13px;
}

.history-card {
    border:
        1px solid #e5e7eb;

    border-radius: 10px;

    padding: 14px;

    margin-bottom: 10px;

    background: #fafafa;
}

.history-header {
    display: flex;

    justify-content: space-between;

    align-items: center;

    gap: 10px;

    margin-bottom: 8px;
}

.history-name {
    font-weight: 800;

    font-size: 16px;
}

.history-date {
    color: #64748b;

    font-size: 12px;
}

.history-data {
    display: grid;

    grid-template-columns:
        repeat(4, 1fr);

    gap: 8px;

    font-size: 13px;
}

.history-data div {
    background: white;

    padding: 9px;

    border-radius: 7px;

    border:
        1px solid #eee;
}

.history-data strong {
    display: block;

    font-size: 16px;

    margin-top: 2px;
}

/* =========================
   比較
========================= */

.compare-good {
    color: #059669;
    font-weight: 800;
}

.compare-bad {
    color: #dc2626;
    font-weight: 800;
}

.compare-normal {
    color: #4f46e5;
    font-weight: 800;
}

.comparison-box {
    display: grid;

    grid-template-columns:
        repeat(3, 1fr);

    gap: 12px;

    margin-top: 15px;
}

.comparison-item {
    padding: 16px;

    border-radius: 10px;

    background: #f8fafc;

    border:
        1px solid #e5e7eb;

    text-align: center;
}

.comparison-item .label {
    color: #64748b;

    font-size: 13px;
}

.comparison-item .number {
    font-size: 25px;

    font-weight: 800;

    margin-top: 5px;
}

/* =========================
   シミュレーション
========================= */

.sim-result {
    margin-top: 20px;
}

.sim-summary {
    display: grid;

    grid-template-columns:
        repeat(4, 1fr);

    gap: 10px;

    margin-bottom: 15px;
}

.sim-box {
    background: #f8fafc;

    border:
        1px solid #e5e7eb;

    border-radius: 10px;

    padding: 13px;

    text-align: center;
}

.sim-box strong {
    display: block;

    font-size: 21px;

    color: #4f46e5;

    margin-top: 4px;
}

/* =========================
   コスト
========================= */

.cost-total {
    display: grid;

    grid-template-columns:
        repeat(4, 1fr);

    gap: 12px;

    margin-top: 18px;
}

.cost-box {
    padding: 16px;

    background:
        linear-gradient(
            135deg,
            #ecfdf5,
            #f0fdf4
        );

    border:
        1px solid #a7f3d0;

    border-radius: 10px;

    text-align: center;
}

.cost-box .label {
    color: #047857;

    font-size: 13px;
}

.cost-box .number {
    color: #065f46;

    font-size: 23px;

    font-weight: 800;
}

hr {
    border: none;

    border-top:
        1px solid #e5e7eb;

    margin: 20px 0;
}


/* =========================
   保存結果グループ
   ========================= */
.history-toolbar { margin-bottom:16px; }
.history-group-create { display:flex; gap:8px; align-items:center; }
.history-group-create input { flex:1; min-width:0; }
.history-group-tabs { display:flex; gap:8px; flex-wrap:wrap; margin-top:12px; }
.history-group-tab {
    display:inline-flex; align-items:center; gap:5px; padding:7px 10px;
    border:1px solid #d1d5db; border-radius:999px; background:#f8fafc;
    color:#374151; cursor:pointer; font-weight:700; font-size:13px;
}
.history-group-tab.active { background:#eef2ff; border-color:#6366f1; color:#3730a3; }
.history-group-tab .count { opacity:.7; font-weight:600; }
.history-group-tab .rename, .history-group-tab .remove {
    border:none; background:transparent; cursor:pointer; padding:1px 3px;
    border-radius:5px; font-size:12px; color:inherit;
}
.history-group-tab .rename:hover, .history-group-tab .remove:hover {
    background:rgba(99,102,241,.12);
}
.history-group-empty {
    margin-top:10px; padding:12px; border-radius:9px;
    background:#f8fafc; border:1px dashed #cbd5e1; color:#64748b; font-size:13px;
}
.history-group-select {
    margin-top:8px; max-width:260px; padding:7px 9px;
    border:1px solid #d1d5db; border-radius:7px; background:white;
}
.history-card-group-actions { display:flex; align-items:center; gap:6px; flex-wrap:wrap; }

@media (max-width: 800px) {

    .grid,
    .grid-3,
    .grid-4,
    .result-grid,
    .comparison-box,
    .sim-summary,
    .cost-total {
        grid-template-columns: 1fr;
    }

    .history-data {
        grid-template-columns:
            repeat(2, 1fr);
    }

    .distribution-row {
        grid-template-columns:
            55px 1fr 85px;

        gap: 6px;
    }

    .item {
        align-items: flex-start;
    }

    .item-actions {
        flex-direction: column;
    }

    header h1 {
        font-size: 22px;
    }
}


.item-drop-count {
    font-size: 12px;
    opacity: 0.75;
    margin-top: 3px;
}

/* 追加機能：検索・並べ替え・バックアップ・結果編集 */
.item-tools{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}
.item-tools input,.item-tools select{flex:1 1 180px;min-width:150px}
.backup-tools{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
.history-edit-btn{margin-left:6px}
.modal-backdrop{position:fixed;inset:0;background:rgba(0,0,0,.45);display:flex;align-items:center;justify-content:center;z-index:9999;padding:20px}
.modal-card{width:min(560px,100%);max-height:90vh;overflow:auto;background:#fff;border-radius:14px;padding:20px;box-shadow:0 12px 40px rgba(0,0,0,.25)}
.modal-card label{display:block;margin-top:12px;margin-bottom:5px}
.modal-actions{display:flex;gap:8px;justify-content:flex-end;margin-top:18px;flex-wrap:wrap}

</style>
</head>


<body>

<header>

    <h1>
         ゲーム ドロップ率計算機
    </h1>

    <p>
        ドロップ率・二項分布・実測値・シミュレーション・周回コストをまとめて計算
    </p>

</header>


<div class="container">


<!-- ==================================================
     アイテム登録
================================================== -->

<section class="card">

    <h2>
        アイテム登録
    </h2>

    <div class="grid">

        <div>

            <label>
                アイテム名
            </label>

            <input
                id="itemName"
                type="text"
                placeholder="例：レア素材"
            >

        </div>


        <div>

            <label>
                ドロップ率
            </label>

            <input
                id="rateInput"
                type="text"
                placeholder="例：1% / 1/100 / 0.5%"
            >
            <small style="display:block; margin-top:6px; color:#b45309; font-weight:600; line-height:1.6;">
                注意：ドロップ率は「%」を付けて入力してください。%を付けない場合、入力した確率とは異なる値として解釈される可能性があります。例：1%、0.5%
            </small>

        
            <div style="margin-top:12px;">
                <label>
                    1回のドロップ個数
                </label>
                <input
                    id="itemDropCount"
                    type="number"
                    min="1"
                    step="1"
                    value="1"
                    placeholder="例：1、2、3"
                >
                <small style="display:block; margin-top:5px; opacity:.75;">
                    1回のドロップで何個出るかを入力します。
                </small>
            </div>
</div>

    </div>


    <div
        style="margin-top:15px;"
        class="flex"
    >

        <button
            class="btn btn-primary"
            onclick="addItem()"
        >
            ＋ アイテムを登録
        </button>

        <span
            id="addMessage"
            class="success-message"
        ></span>

    </div>


    <div class="notice">

        ドロップ率は
        「1%」「0.5%」「0.01%」
        のほか、
        「1/100」「1/256」
        のような分数形式にも対応しています。

    </div>

</section>


<!-- ==================================================
     登録アイテム
================================================== -->

<section class="card">

    <h2>
        登録アイテム
    </h2>

    
    <div class="item-tools">
        <input id="itemSearch" type="search" placeholder=" アイテム名を検索"
               oninput="itemSearchText=this.value; renderItems();">
        <select id="itemSort" onchange="itemSortMode=this.value; renderItems();">
            <option value="registered">登録順</option>
            <option value="name">名前順</option>
            <option value="rateAsc">ドロップ率が低い順</option>
            <option value="rateDesc">ドロップ率が高い順</option>
            <option value="dropCountAsc">1回の個数が少ない順</option>
            <option value="dropCountDesc">1回の個数が多い順</option>
        </select>
    </div>

<div
        id="itemList"
        class="item-list"
    ></div>

</section>


<!-- ==================================================
     基本計算
================================================== -->

<section class="card">

    <h2 id="calculatorTitle">
        ドロップ率計算
    </h2>


    <div class="grid">

        <div>

            <label>
                現在のドロップ率
            </label>

            <div
                id="currentRateDisplay"
                style="
                    font-size:20px;
                    font-weight:bold;
                    color:#4f46e5;
                "
            >
                -
            </div>

        </div>


        <div>

            <label>
                試行回数
            </label>

            <div class="counter">

                <button
                    onclick="changeTrials(-1)"
                >
                    −
                </button>

                <input
                    id="trialCount"
                    type="number"
                    min="0"
                    value="0"
                    oninput="updateCalculation()"
                >

                <button
                    onclick="changeTrials(1)"
                >
                    ＋
                </button>

            </div>

        </div>

    </div>


    <div
        style="margin-top:20px;"
        class="result-grid"
    >

        <div class="result highlight">

            <div class="title">
                1回以上ドロップする確率
            </div>

            <div
                id="dropProbability"
                class="value"
            >
                0%
            </div>

        </div>


        <div class="result">

            <div class="title">
                1回もドロップしない確率
            </div>

            <div
                id="noDropProbability"
                class="value"
            >
                100%
            </div>

        </div>


        <div class="result">

            <div class="title">
                期待値
            </div>

            <div
                id="expectedValue"
                class="value"
            >
                0個
            </div>

        </div>


        <div class="result">

            <div class="title">
                平均何回に1個？
            </div>

            <div
                id="averageTrials"
                class="value"
            >
                -
            </div>

        </div>


        <div class="result">

            <div class="title">
                次の1回でドロップする確率
            </div>

            <div
                id="nextProbability"
                class="value"
            >
                0%
            </div>

        </div>


        <div class="result">

            <div class="title">
                現在の試行回数
            </div>

            <div
                id="missCount"
                class="value"
            >
                0回
            </div>

        </div>

    </div>

</section>


<!-- ==================================================
     実測値 vs 理論値
================================================== -->

<section class="card">

    <h2>
         実測値と理論値の比較
    </h2>


    <div class="grid-3">

        <div>

            <label>
                実際の試行回数
            </label>

            <input
                id="actualTrials"
                type="number"
                min="0"
                value="0"
                oninput="updateActualComparison()"
            >

        </div>


        <div>

            <label>
                実際のドロップ個数
            </label>

            <input
                id="actualDrops"
                type="number"
                min="0"
                value="0"
                oninput="updateActualComparison()"
            >

        </div>


        <div>

            <label>
                メモ
            </label>

            <input
                id="actualMemo"
                type="text"
                placeholder="例：イベント周回"
            >

        </div>

    </div>


    <div
        id="comparisonResult"
        class="comparison-box"
    ></div>


    <div
        id="comparisonMessage"
        style="margin-top:15px;"
    ></div>


    <div
        style="margin-top:15px;"
        class="flex"
    >

        <button
            class="btn btn-success"
            onclick="saveResult()"
        >
             実測結果を保存
        </button>

    </div>

</section>


<!-- ==================================================
     モンテカルロシミュレーション
================================================== -->

<section class="card">

    <h2>
         モンテカルロシミュレーション
    </h2>


    <p style="color:#64748b;font-size:14px;">

        実際にランダム抽選を大量に行い、
        理論上の二項分布と比較できます。

    </p>


    <div class="grid-3">

        <div>

            <label>
                1回のシミュレーションの試行回数
            </label>

            <input
                id="simulationTrials"
                type="number"
                min="1"
                value="100"
            >

        </div>


        <div>

            <label>
                シミュレーション回数
            </label>

            <select
                id="simulationCount"
            >

                <option value="1000">
                    1,000回
                </option>

                <option value="10000"
                        selected>
                    10,000回
                </option>

                <option value="100000">
                    100,000回
                </option>

            </select>

        </div>


        <div
            style="
                display:flex;
                align-items:end;
            "
        >

            <button
                class="btn btn-purple"
                style="width:100%;"
                onclick="runSimulation()"
            >
                 シミュレーション実行
            </button>

        </div>

    </div>


    <div
        id="simulationResult"
        class="sim-result"
    ></div>

</section>


<!-- ==================================================
     実測履歴
================================================== -->

<section class="card">

    <h2>
         保存したドロップ結果
    </h2>
    <div class="card" style="margin-top:12px;">
        <h3> データのバックアップ</h3>
        <div class="backup-tools">
            <button class="btn" onclick="exportAppData()">⬇ データを書き出す</button>
            <button class="btn" onclick="document.getElementById('backupFileInput').click()">⬆ データを読み込む</button>
            <input id="backupFileInput" type="file" accept=".json,application/json"
                   style="display:none" onchange="importAppData(event)">
        </div>
        <small style="display:block;margin-top:7px;opacity:.75;">
            アイテム・保存結果・グループ設定をJSONファイルに保存／復元できます。
        </small>
    </div>


    <div class="history-toolbar">
        <div class="history-group-create">
            <input id="newHistoryGroupName" type="text"
                placeholder="新しいグループ名（例：イベント周回）"
                maxlength="40"
                onkeydown="if(event.key === 'Enter') addHistoryGroup()">
            <button class="btn btn-primary" onclick="addHistoryGroup()">
                ＋ グループを追加
            </button>
        </div>
        <div id="historyGroupTabs" class="history-group-tabs"></div>
    </div>

    <div id="historyList"></div>


    <button
        class="btn btn-danger"
        onclick="clearHistory()"
        style="margin-top:10px;"
    >
        保存履歴をすべて削除
    </button>

</section>


</div>


<script>

/* ==================================================
   データ
================================================== */

let items =
    JSON.parse(
        localStorage.getItem(
            "dropItems"
        ) || "[]"
    );

let history =
    JSON.parse(
        localStorage.getItem(
            "dropHistory"
        ) || "[]"
    );

let historyGroups =
    JSON.parse(
        localStorage.getItem(
            "dropHistoryGroups"
        ) || "[]"
    );

let selectedHistoryGroupId =
    localStorage.getItem(
        "selectedDropHistoryGroup"
    ) || "all";

function saveHistoryGroups() {
    localStorage.setItem(
        "dropHistoryGroups",
        JSON.stringify(historyGroups)
    );
}

function saveSelectedHistoryGroup() {
    localStorage.setItem(
        "selectedDropHistoryGroup",
        selectedHistoryGroupId
    );
}

function getHistoryGroupName(groupId) {
    const group = historyGroups.find(g => g.id === groupId);
    return group ? group.name : "未分類";
}

function normalizeHistoryGroups() {
    historyGroups = historyGroups.filter(
        group => group && group.id && typeof group.name === "string"
    );

    history.forEach(result => {
        if (
            result.groupId &&
            !historyGroups.some(group => group.id === result.groupId)
        ) {
            result.groupId = null;
        }
    });

    if (
        selectedHistoryGroupId !== "all" &&
        selectedHistoryGroupId !== "ungrouped" &&
        !historyGroups.some(group => group.id === selectedHistoryGroupId)
    ) {
        selectedHistoryGroupId = "all";
    }

    saveHistoryGroups();
    localStorage.setItem("dropHistory", JSON.stringify(history));
}

normalizeHistoryGroups();

  // 既存アイテムとの互換性：未設定なら1個
  items.forEach(item => {
    const n = Number(item.dropCount);
    item.dropCount = Number.isFinite(n) && n >= 1 ? Math.floor(n) : 1;
  });
  localStorage.setItem("dropItems", JSON.stringify(items));


let currentItemId = null;

let itemSearchText = "";
let itemSortMode = "registered";


/* ==================================================
   表示
================================================== */

function formatPercent(value) {

    if (!isFinite(value)) {
        return "-";
    }

    if (value === 0) {
        return "0%";
    }

    if (value >= 100) {
        return "100%";
    }

    if (value >= 10) {
        return value.toFixed(2) + "%";
    }

    if (value >= 0.1) {
        return value.toFixed(3) + "%";
    }

    return value.toFixed(5) + "%";
}


function formatNumber(value) {

    if (!isFinite(value)) {
        return "-";
    }

    if (Number.isInteger(value)) {

        return value.toLocaleString(
            "ja-JP"
        );
    }

    return value.toLocaleString(
        "ja-JP",
        {
            maximumFractionDigits: 4
        }
    );
}


/* ==================================================
   ドロップ率入力
================================================== */

function parseRate(input) {

    if (!input) {
        return null;
    }

    let text =
        input
            .trim()
            .replace(
                /％/g,
                "%"
            )
            .replace(
                /\s/g,
                ""
            );


    if (text.includes("/")) {

        const parts =
            text.split("/");

        if (parts.length !== 2) {
            return null;
        }

        const numerator =
            Number(parts[0]);

        const denominator =
            Number(parts[1]);

        if (
            !isFinite(numerator) ||
            !isFinite(denominator) ||
            denominator <= 0 ||
            numerator < 0
        ) {
            return null;
        }

        return (
            numerator /
            denominator
        );
    }


    if (text.endsWith("%")) {

        const value =
            Number(
                text.substring(
                    0,
                    text.length - 1
                )
            );

        if (
            !isFinite(value) ||
            value < 0
        ) {
            return null;
        }

        return value / 100;
    }


    const value =
        Number(text);

    if (
        !isFinite(value) ||
        value < 0
    ) {
        return null;
    }

    if (value <= 1) {
        return value;
    }

    return value / 100;
}


/* ==================================================
   アイテム登録
================================================== */

function addItem() {
    const dropCount =
        Math.max(
            1,
            Math.floor(
                Number(
                    document.getElementById("itemDropCount")?.value
                ) || 1
            )
        );


    const name =
        document
            .getElementById(
                "itemName"
            )
            .value
            .trim();


    const rateText =
        document
            .getElementById(
                "rateInput"
            )
            .value
            .trim();


    const rate =
        parseRate(rateText);


    if (!name) {

        alert(
            "アイテム名を入力してください。"
        );

        return;
    }


    if (
        rate === null ||
        rate < 0 ||
        rate > 1
    ) {

        alert(
            "ドロップ率を正しく入力してください。"
        );

        return;
    }


    const item = {

        id:
            Date.now().toString(),

        name:
            name,

        rate:
            rate,

        dropCount:
            dropCount,


        trials:
            0,

        createdAt:
            new Date().toISOString()
    };


    items.push(item);


    localStorage.setItem(
        "dropItems",
        JSON.stringify(items)
    );


    currentItemId =
        item.id;


    document.getElementById(
        "itemName"
    ).value = "";


    document.getElementById(
        "rateInput"
    ).value = "";


    document.getElementById(
        "itemDropCount"
    ).value = "1";


    document.getElementById(
        "addMessage"
    ).textContent =
        "アイテムを登録しました。";


    setTimeout(() => {

        document.getElementById(
            "addMessage"
        ).textContent = "";

    }, 2000);


    renderItems();

    updateCalculation();
}


function selectItem(id) {

    currentItemId = id;


    const item =
        items.find(
            i => i.id === id
        );


    if (!item) {
        return;
    }


    document.getElementById(
        "trialCount"
    ).value =
        item.trials || 0;


    renderItems();

    updateCalculation();
}


function deleteItem(id) {
    // HTMLのonclickから渡されるIDは文字列になるため、型をそろえて比較する。
    const targetId = String(id);
    const item = items.find(i => String(i.id) === targetId);

    if (!item) {
        console.warn("削除対象のアイテムが見つかりません:", id);
        return;
    }

    if (!confirm(`「${item.name}」を削除しますか？`)) {
        return;
    }

    items = items.filter(i => String(i.id) !== targetId);
    localStorage.setItem("dropItems", JSON.stringify(items));

    if (String(currentItemId) === targetId) {
        currentItemId = items.length > 0 ? items[0].id : null;
    }

    renderItems();
    updateCalculation();
}


function renderItems() {

    const container =
        document.getElementById("itemList");

    const keyword =
        itemSearchText.trim().toLowerCase();

    let visibleItems =
        items.filter(item =>
            !keyword ||
            String(item.name || "").toLowerCase().includes(keyword)
        );

    visibleItems.sort((a, b) => {
        const ca = Math.max(1, Number(a.dropCount) || 1);
        const cb = Math.max(1, Number(b.dropCount) || 1);

        switch (itemSortMode) {
            case "name":
                return String(a.name || "").localeCompare(String(b.name || ""), "ja");
            case "rateAsc":
                return Number(a.rate || 0) - Number(b.rate || 0);
            case "rateDesc":
                return Number(b.rate || 0) - Number(a.rate || 0);
            case "dropCountAsc":
                return ca - cb;
            case "dropCountDesc":
                return cb - ca;
            default:
                return items.indexOf(a) - items.indexOf(b);
        }
    });

    if (visibleItems.length === 0) {
        container.innerHTML = `<div class="empty">${
            items.length === 0
                ? "まだアイテムが登録されていません。"
                : "検索条件に一致するアイテムがありません。"
        }</div>`;
        return;
    }

    container.innerHTML =
        visibleItems.map(item => {
            const active =
                item.id === currentItemId ? "active" : "";
            return `

                <div
                    class="item ${active}"
                >

                    <div
                        class="item-info"
                        onclick="
                            selectItem(
                                '${item.id}'
                            )
                        "
                    >

                        <div class="item-name">
                            ${escapeHtml(
                                item.name
                            )}
                        </div>
                        <div class="item-drop-count">
                            1回で ${Math.max(1, Number(item.dropCount) || 1)}個
                        </div>


                        <div class="item-rate">

                            ドロップ率：
                            ${formatPercent(
                                item.rate * 100
                            )}

                            ／

                            試行回数：
                            ${item.trials.toLocaleString()}回

                        </div>

                    </div>


                    <div
                        class="item-actions"
                    >

                        <button
                            class="small-btn"
                            style="
                                background:#e0e7ff;
                                color:#3730a3;
                            "
                            onclick="
                                selectItem(
                                    '${item.id}'
                                )
                            "
                        >
                            選択
                        </button>


                        <button
                            class="small-btn"
                            style="
                                background:#fee2e2;
                                color:#991b1b;
                            "
                            onclick="
                                deleteItem(
                                    '${item.id}'
                                )
                            "
                        >
                            削除
                        </button>

                    </div>

                </div>

            `;
        }).join("");
}

function changeTrials(amount) {

    if (!currentItemId) {

        alert(
            "先にアイテムを登録してください。"
        );

        return;
    }


    const input =
        document.getElementById(
            "trialCount"
        );


    let value =
        Number(input.value) || 0;


    value += amount;


    if (value < 0) {
        value = 0;
    }


    input.value =
        value;


    updateCalculation();
}


/* ==================================================
   二項分布
================================================== */

function logCombination(n, k) {

    if (
        k < 0 ||
        k > n
    ) {
        return -Infinity;
    }


    k =
        Math.min(
            k,
            n - k
        );


    let result = 0;


    for (
        let i = 1;
        i <= k;
        i++
    ) {

        result +=
            Math.log(
                n - k + i
            ) -
            Math.log(i);
    }


    return result;
}


function binomialProbability(
    n,
    k,
    p
) {

    if (
        k < 0 ||
        k > n
    ) {
        return 0;
    }


    if (p === 0) {
        return k === 0
            ? 1
            : 0;
    }


    if (p === 1) {
        return k === n
            ? 1
            : 0;
    }


    const logProbability =
        logCombination(
            n,
            k
        ) +
        k * Math.log(p) +
        (n - k) *
        Math.log(1 - p);


    return Math.exp(
        logProbability
    );
}

/*
 * n回の試行で、ドロップ数が desired 個以上になる確率。
 * 以前この関数が削除され、モンテカルロ結果の描画時に
 * ReferenceError が発生していました。
 */
function probabilityAtLeast(n, desired, p) {
    n = Math.floor(Number(n));
    desired = Math.floor(Number(desired));
    p = Number(p);

    if (!Number.isFinite(n) || !Number.isFinite(desired) || !Number.isFinite(p)) {
        return 0;
    }
    if (desired <= 0) return 1;
    if (n < 0 || desired > n || p <= 0) return 0;
    if (p >= 1) return 1;

    // 補集合 P(X >= desired) = 1 - P(X < desired) を計算
    let below = 0;
    for (let k = 0; k < desired; k++) {
        below += binomialProbability(n, k, p);
        if (below >= 1) return 0;
    }
    return Math.max(0, Math.min(1, 1 - below));
}





/* ==================================================
   二項分布表示
================================================== */




/* ==================================================
   基本計算
================================================== */

function updateCalculation() {

    if (!currentItemId) {

        document.getElementById(
            "calculatorTitle"
        ).textContent =
            "ドロップ率計算";


        document.getElementById(
            "currentRateDisplay"
        ).textContent =
            "-";


        document.getElementById(
            "dropProbability"
        ).textContent =
            "0%";


        document.getElementById(
            "noDropProbability"
        ).textContent =
            "100%";


        document.getElementById(
            "expectedValue"
        ).textContent =
            "0個";


        document.getElementById(
            "averageTrials"
        ).textContent =
            "-";


        document.getElementById(
            "nextProbability"
        ).textContent =
            "0%";


        document.getElementById(
            "missCount"
        ).textContent =
            "0回";


updateActualComparison();

        return;
    }


    const item =
        items.find(
            i =>
                i.id ===
                currentItemId
        );


    if (!item) {
        return;
    }


    const rate =
        item.rate;


    let trials =
        Number(
            document.getElementById(
                "trialCount"
            ).value
        ) || 0;


    trials =
        Math.max(
            0,
            Math.floor(trials)
        );


    item.trials =
        trials;


    localStorage.setItem(
        "dropItems",
        JSON.stringify(items)
    );


    document.getElementById(
        "calculatorTitle"
    ).textContent =
        "ドロップ率計算 - " +
        item.name;


    document.getElementById(
        "currentRateDisplay"
    ).textContent =
        formatPercent(
            rate * 100
        );


    let noDrop;


    if (rate === 0) {

        noDrop = 1;

    } else if (rate === 1) {

        noDrop =
            trials > 0
                ? 0
                : 1;

    } else {

        noDrop =
            Math.pow(
                1 - rate,
                trials
            );
    }


    let dropProbability =
        1 - noDrop;


    dropProbability =
        Math.max(
            0,
            Math.min(
                1,
                dropProbability
            )
        );


    document.getElementById(
        "dropProbability"
    ).textContent =
        formatPercent(
            dropProbability * 100
        );


    document.getElementById(
        "noDropProbability"
    ).textContent =
        formatPercent(
            noDrop * 100
        );


    const expected =
        trials * rate;


    document.getElementById(
        "expectedValue"
    ).textContent =
        formatNumber(
            expected
        ) +
        "個";


    document.getElementById(
        "averageTrials"
    ).textContent =
        rate > 0
            ? formatNumber(
                1 / rate
              ) +
              "回に1個"
            : "-";


    document.getElementById(
        "nextProbability"
    ).textContent =
        formatPercent(
            rate * 100
        );


    document.getElementById(
        "missCount"
    ).textContent =
        trials.toLocaleString() +
        "回";

updateActualComparison();

    renderItems();
}


/* ==================================================
   必要試行回数
================================================== */

function requiredTrials(
    rate,
    target
) {

    if (rate <= 0) {
        return Infinity;
    }


    if (rate >= 1) {
        return 1;
    }


    const n =
        Math.log(
            1 - target
        ) /
        Math.log(
            1 - rate
        );


    return Math.ceil(n);
}


function requiredTrialsForDrops(
    rate,
    desired,
    target
) {

    if (rate <= 0) {
        return Infinity;
    }


    if (rate >= 1) {
        return desired;
    }


    let low =
        desired;


    let high =
        Math.max(
            desired,
            Math.ceil(
                desired /
                rate *
                2
            )
        );


    while (
        probabilityAtLeast(
            high,
            desired,
            rate
        ) < target
    ) {

        high *= 2;


        if (
            high >
            1000000000
        ) {

            return Infinity;
        }
    }


    while (
        low < high
    ) {

        const mid =
            Math.floor(
                (low + high) / 2
            );


        const probability =
            probabilityAtLeast(
                mid,
                desired,
                rate
            );


        if (
            probability >=
            target
        ) {

            high =
                mid;

        } else {

            low =
                mid + 1;
        }
    }


    return low;
}





/* ==================================================
   欲しい個数
================================================== */



/* ==================================================
   実測値比較
================================================== */

function updateActualComparison() {

    const container =
        document.getElementById(
            "comparisonResult"
        );


    const message =
        document.getElementById(
            "comparisonMessage"
        );


    if (!currentItemId) {

        container.innerHTML =
            "";

        message.innerHTML =
            "";

        return;
    }


    const item =
        items.find(
            i =>
                i.id ===
                currentItemId
        );


    if (!item) {
        return;
    }


    const trials =
        Number(
            document.getElementById(
                "actualTrials"
            ).value
        ) || 0;


    const drops =
        Number(
            document.getElementById(
                "actualDrops"
            ).value
        ) || 0;


    if (trials <= 0) {

        container.innerHTML = `
            <div
                class="comparison-item"
                style="
                    grid-column:1/-1;
                "
            >
                試行回数を入力してください。
            </div>
        `;

        message.innerHTML =
            "";

        return;
    }


    if (drops > trials) {

        container.innerHTML = `
            <div
                class="comparison-item"
                style="
                    grid-column:1/-1;
                    color:#dc2626;
                "
            >
                ドロップ個数が試行回数を超えています。
            </div>
        `;

        message.innerHTML =
            "";

        return;
    }


    const actualRate =
        drops /
        trials;


    const theoreticalRate =
        item.rate;


    const difference =
        actualRate -
        theoreticalRate;


    const differencePoints =
        difference * 100;


    /*
       標準偏差

       Bernoulli試行の
       実測率の標準誤差

       sqrt(p(1-p)/n)
    */

    const standardError =
        Math.sqrt(
            theoreticalRate *
            (1 - theoreticalRate) /
            trials
        );


    const z =
        standardError > 0
            ? difference /
              standardError
            : 0;


    let evaluation;


    if (
        Math.abs(z) < 2
    ) {

        evaluation = `
            <span class="compare-normal">
                理論値から大きく外れていない範囲です。
            </span>
        `;

    } else if (
        z >= 2
    ) {

        evaluation = `
            <span class="compare-good">
                理論値より多くドロップしています。
            </span>
        `;

    } else {

        evaluation = `
            <span class="compare-bad">
                理論値より少なくドロップしています。
            </span>
        `;
    }


    container.innerHTML = `

        <div class="comparison-item">

            <div class="label">
                理論ドロップ率
            </div>

            <div class="number">
                ${formatPercent(
                    theoreticalRate *
                    100
                )}
            </div>

        </div>


        <div class="comparison-item">

            <div class="label">
                実測ドロップ率
            </div>

            <div class="number">
                ${formatPercent(
                    actualRate *
                    100
                )}
            </div>

        </div>


        <div class="comparison-item">

            <div class="label">
                理論値との差
            </div>

            <div
                class="number ${
                    difference >= 0
                        ? "compare-good"
                        : "compare-bad"
                }"
            >

                ${
                    difference >= 0
                        ? "+"
                        : ""
                }

                ${differencePoints.toFixed(3)}%

            </div>

        </div>

    `;


    message.innerHTML = `

        <div class="notice">

            <strong>
                ${item.name}
            </strong>

            を ${trials.toLocaleString()}回試行し、
            ${drops.toLocaleString()}個ドロップ。

            <br><br>

            理論上の期待値：
            <strong>
                ${formatNumber(
                    trials *
                    theoreticalRate
                )}個
            </strong>

            <br>

            実測値：
            <strong>
                ${drops.toLocaleString()}個
            </strong>

            <br>

            判定：
            ${evaluation}

        </div>

    `;
}


/* ==================================================
   実測結果保存
================================================== */

function saveResult() {

    if (!currentItemId) {

        alert(
            "先にアイテムを選択してください。"
        );

        return;
    }


    const item =
        items.find(
            i =>
                i.id ===
                currentItemId
        );


    if (!item) {
        return;
    }


    const trials =
        Number(
            document.getElementById(
                "actualTrials"
            ).value
        ) || 0;


    const drops =
        Number(
            document.getElementById(
                "actualDrops"
            ).value
        ) || 0;


    const memo =
        document.getElementById(
            "actualMemo"
        ).value.trim();


    if (
        trials < 0 ||
        drops < 0 ||
        drops > trials
    ) {

        alert(
            "試行回数とドロップ個数を正しく入力してください。"
        );

        return;
    }


    const actualRate =
        trials > 0
            ? drops / trials
            : 0;


    const result = {

        id:
            Date.now().toString(),

        itemId:
            item.id,

        itemName:
            item.name,

        theoreticalRate:
            item.rate,

        trials:
            trials,

        drops:
            drops,

        actualRate:
            actualRate,

        memo:
            memo,

        groupId:
            null,

        date:
            new Date().toISOString()
    };


    history.unshift(
        result
    );


    localStorage.setItem(
        "dropHistory",
        JSON.stringify(history)
    );


    renderHistory();


    alert(
        "実測結果を保存しました。"
    );
}


/* ==================================================
   履歴
================================================== */


function addHistoryGroup() {
    const input = document.getElementById("newHistoryGroupName");
    const name = input.value.trim();

    if (!name) {
        alert("グループ名を入力してください。");
        input.focus();
        return;
    }

    if (historyGroups.some(
        group => group.name.trim().toLowerCase() === name.toLowerCase()
    )) {
        alert("同じ名前のグループがすでにあります。");
        input.focus();
        return;
    }

    const group = {
        id: "group-" + Date.now() + "-" +
            Math.random().toString(36).slice(2, 8),
        name: name,
        createdAt: new Date().toISOString()
    };

    historyGroups.push(group);
    selectedHistoryGroupId = group.id;
    input.value = "";

    saveHistoryGroups();
    saveSelectedHistoryGroup();
    renderHistory();
}

function renameHistoryGroup(id) {
    const group = historyGroups.find(g => g.id === id);
    if (!group) return;

    const name = prompt("新しいグループ名を入力してください。", group.name);
    if (name === null) return;

    const trimmed = name.trim();
    if (!trimmed) {
        alert("グループ名を空にすることはできません。");
        return;
    }

    if (historyGroups.some(
        g => g.id !== id &&
            g.name.trim().toLowerCase() === trimmed.toLowerCase()
    )) {
        alert("同じ名前のグループがすでにあります。");
        return;
    }

    group.name = trimmed;
    saveHistoryGroups();
    renderHistory();
}

function deleteHistoryGroup(id) {
    const group = historyGroups.find(g => g.id === id);
    if (!group) return;

    const count = history.filter(result => result.groupId === id).length;
    const message = count > 0
        ? `「${group.name}」を削除しますか？\nこのグループ内の${count}件の保存結果は「未分類」に移動します。`
        : `「${group.name}」を削除しますか？`;

    if (!confirm(message)) return;

    history.forEach(result => {
        if (result.groupId === id) result.groupId = null;
    });

    historyGroups = historyGroups.filter(g => g.id !== id);

    if (selectedHistoryGroupId === id) {
        selectedHistoryGroupId = "all";
    }

    saveHistoryGroups();
    saveSelectedHistoryGroup();
    localStorage.setItem("dropHistory", JSON.stringify(history));
    renderHistory();
}

function selectHistoryGroup(groupId) {
    selectedHistoryGroupId = groupId;
    saveSelectedHistoryGroup();
    renderHistory();
}

function moveHistoryToGroup(resultId, groupId) {
    const result = history.find(item => item.id === resultId);
    if (!result) return;

    result.groupId = groupId === "ungrouped" ? null : groupId;
    localStorage.setItem("dropHistory", JSON.stringify(history));
    renderHistory();
}

function renderHistoryGroupTabs() {
    const container = document.getElementById("historyGroupTabs");
    if (!container) return;

    const allCount = history.length;
    const ungroupedCount = history.filter(result => !result.groupId).length;

    let html = `
        <button class="history-group-tab ${
            selectedHistoryGroupId === "all" ? "active" : ""
        }" onclick="selectHistoryGroup('all')">
            すべて <span class="count">${allCount}</span>
        </button>
        <button class="history-group-tab ${
            selectedHistoryGroupId === "ungrouped" ? "active" : ""
        }" onclick="selectHistoryGroup('ungrouped')">
            未分類 <span class="count">${ungroupedCount}</span>
        </button>
    `;

    html += historyGroups.map(group => {
        const count = history.filter(
            result => result.groupId === group.id
        ).length;

        return `
            <div class="history-group-tab ${
                selectedHistoryGroupId === group.id ? "active" : ""
            }">
                <button class="rename" title="グループを選択"
                    onclick="selectHistoryGroup('${group.id}')">
                    ${escapeHtml(group.name)}
                    <span class="count">${count}</span>
                </button>
                <button class="rename" title="名前を変更"
                    onclick="renameHistoryGroup('${group.id}')"></button>
                <button class="remove" title="グループを削除"
                    onclick="deleteHistoryGroup('${group.id}')">×</button>
            </div>
        `;
    }).join("");

    container.innerHTML = html;
}

function renderHistoryGroupSelector(result) {
    let options = `
        <option value="ungrouped" ${
            !result.groupId ? "selected" : ""
        }>未分類</option>
    `;

    options += historyGroups.map(group => `
        <option value="${group.id}" ${
            result.groupId === group.id ? "selected" : ""
        }>${escapeHtml(group.name)}</option>
    `).join("");

    return `
        <select class="history-group-select"
            aria-label="保存結果のグループ"
            onchange="moveHistoryToGroup('${result.id}', this.value)">
            ${options}
        </select>
    `;
}

function renderHistory() {
    const container = document.getElementById("historyList");

    renderHistoryGroupTabs();

    if (history.length === 0) {
        container.innerHTML = `
            <div class="empty">保存された結果はありません。</div>
        `;
        return;
    }

    let visibleHistory = history;

    if (selectedHistoryGroupId === "ungrouped") {
        visibleHistory = history.filter(result => !result.groupId);
    } else if (selectedHistoryGroupId !== "all") {
        visibleHistory = history.filter(
            result => result.groupId === selectedHistoryGroupId
        );
    }

    if (visibleHistory.length === 0) {
        const label = selectedHistoryGroupId === "ungrouped"
            ? "未分類"
            : getHistoryGroupName(selectedHistoryGroupId);

        container.innerHTML = `
            <div class="history-group-empty">
                「${escapeHtml(label)}」には保存結果がありません。
            </div>
        `;
        return;
    }

    container.innerHTML = visibleHistory.map(result => {
        const date = new Date(result.date);
        const difference =
            (result.actualRate - result.theoreticalRate) * 100;

        return `
            <div class="history-card">
                <div class="history-header">
                    <div>
                        <div class="history-name">
                            ${escapeHtml(result.itemName)}
                        </div>
                        <div class="history-date">
                            ${date.toLocaleString("ja-JP")}
                        </div>
                    </div>

                    <div class="history-card-group-actions">
                        ${renderHistoryGroupSelector(result)}
                        <button
                            class="small-btn"
                            style="background:#fee2e2;color:#991b1b;"
                            onclick="deleteHistory('${result.id}')">
                            削除
                        </button>
<button class="btn history-edit-btn" onclick="editHistoryResult('${result.id}')"> 編集</button>
                    </div>
                </div>

                <div class="history-data">
                    <div>
                        理論値
                        <strong>${formatPercent(
                            result.theoreticalRate * 100
                        )}</strong>
                    </div>
                    <div>
                        実測値
                        <strong>${formatPercent(
                            result.actualRate * 100
                        )}</strong>
                    </div>
                    <div>
                        試行回数
                        <strong>${result.trials.toLocaleString()}回</strong>
                    </div>
                    <div>
                        ドロップ数
                        <strong>${result.drops.toLocaleString()}個</strong>
                    </div>
                    <div>
                        理論との差
                        <strong class="${
                            difference >= 0 ? "compare-good" : "compare-bad"
                        }">
                            ${difference >= 0 ? "+" : ""}
                            ${difference.toFixed(3)}%
                        </strong>
                    </div>
                    <div style="grid-column:span 3;">
                        メモ
                        <strong style="font-size:14px;">
                            ${
                                result.memo
                                    ? escapeHtml(result.memo)
                                    : "なし"
                            }
                        </strong>
                    </div>
                </div>
            </div>
        `;
    }).join("");
}

function deleteHistory(id) {
    // 保存データのIDが数値でも文字列でも確実に一致させる。
    const targetId = String(id);
    const exists = history.some(result => String(result.id) === targetId);
    if (!exists) {
        console.warn("削除対象の保存結果が見つかりません:", id);
        return;
    }

    if (!confirm("この保存結果を削除しますか？")) {
        return;
    }

    history = history.filter(result => String(result.id) !== targetId);
    localStorage.setItem("dropHistory", JSON.stringify(history));
    renderHistory();
}

function clearHistory() {
    if (history.length === 0) {
        alert("削除する保存履歴はありません。");
        return;
    }

    if (!confirm(`保存履歴をすべて削除しますか？\n${history.length}件の結果が削除されます。この操作は元に戻せません。`)) {
        return;
    }

    history = [];
    selectedHistoryGroupId = "all";
    localStorage.setItem("dropHistory", "[]");
    saveSelectedHistoryGroup();
    renderHistory();
}

/* ==================================================
   モンテカルロ
================================================== */

function runSimulation() {

    if (!currentItemId) {

        alert(
            "先にアイテムを選択してください。"
        );

        return;
    }


    const item =
        items.find(
            i =>
                i.id ===
                currentItemId
        );


    if (!item) {
        return;
    }


    // 入力値の異常値や極端に重い計算を防ぐ
    const trials = Math.min(100000, Math.max(1, Math.floor(
        Number(document.getElementById("simulationTrials").value) || 1
    )));
    document.getElementById("simulationTrials").value = trials;

    const requestedSimulationCount = Math.max(1, Math.floor(
        Number(document.getElementById("simulationCount").value) || 10000
    ));
    // 最大約500万回の抽選に制限し、ブラウザが固まるのを防ぐ
    const simulationCount = Math.min(
        requestedSimulationCount,
        Math.max(1, Math.floor(5000000 / trials))
    );


    /*
       結果を保存

       0～trials個
    */

    const results =
        new Array(
            trials + 1
        ).fill(0);


    let totalDrops = 0;


    for (
        let simulation = 0;
        simulation <
        simulationCount;
        simulation++
    ) {

        let drops = 0;


        for (
            let i = 0;
            i < trials;
            i++
        ) {

            if (
                Math.random() <
                item.rate
            ) {

                drops++;
            }
        }


        results[drops]++;

        totalDrops +=
            drops;
    }


    const average =
        totalDrops /
        simulationCount;


    /*
       理論期待値
    */

    const theoretical =
        trials *
        item.rate;


    /*
       0～5個 + 6個以上
    */

    let rows = [];


    const maxExact =
        Math.min(
            5,
            trials
        );


    for (
        let k = 0;
        k <= maxExact;
        k++
    ) {

        const simProbability =
            results[k] /
            simulationCount;


        const theoreticalProbability =
            binomialProbability(
                trials,
                k,
                item.rate
            );


        rows.push({

            label:
                `${k}個`,

            simulated:
                simProbability,

            theoretical:
                theoreticalProbability
        });
    }


    if (
        trials >= 6
    ) {

        let simSixPlus = 0;


        for (
            let k = 6;
            k <= trials;
            k++
        ) {

            simSixPlus +=
                results[k];
        }


        rows.push({

            label:
                "6個以上",

            simulated:
                simSixPlus /
                simulationCount,

            theoretical:
                probabilityAtLeast(
                    trials,
                    6,
                    item.rate
                )
        });
    }


    const container =
        document.getElementById(
            "simulationResult"
        );


    container.innerHTML = `

        <div class="sim-summary">

            <div class="sim-box">

                試行回数

                <strong>
                    ${trials.toLocaleString()}回
                </strong>

            </div>


            <div class="sim-box">

                シミュレーション回数

                <strong>
                    ${simulationCount.toLocaleString()}回
                </strong>

            </div>


            <div class="sim-box">

                シミュレーション平均

                <strong>
                    ${average.toFixed(4)}個
                </strong>

            </div>


            <div class="sim-box">

                理論上の期待値

                <strong>
                    ${theoretical.toFixed(4)}個
                </strong>

            </div>

        </div>


        <table>

            <thead>

                <tr>

                    <th>
                        ドロップ数
                    </th>

                    <th>
                        シミュレーション
                    </th>

                    <th>
                        理論値
                    </th>

                    <th>
                        差
                    </th>

                </tr>

            </thead>


            <tbody>

                ${
                    rows.map(row => {

                        const difference =
                            (
                                row.simulated -
                                row.theoretical
                            ) * 100;


                        return `

                            <tr>

                                <td>
                                    <strong>
                                        ${row.label}
                                    </strong>
                                </td>

                                <td>
                                    ${formatPercent(
                                        row.simulated *
                                        100
                                    )}
                                </td>

                                <td>
                                    ${formatPercent(
                                        row.theoretical *
                                        100
                                    )}
                                </td>

                                <td>
                                    ${
                                        difference >= 0
                                            ? "+"
                                            : ""
                                    }

                                    ${difference.toFixed(3)}%
                                </td>

                            </tr>

                        `;

                    }).join("")
                }

            </tbody>

        </table>


        <div class="notice">
            シミュレーション結果は毎回ランダムに変化します。
            シミュレーション回数を増やすほど、理論値に近づきやすくなります。
            ${simulationCount < requestedSimulationCount ? `<br>計算負荷を抑えるため、今回の実行回数は ${simulationCount.toLocaleString()} 回に調整しました。試行回数を減らすと、より多くのシミュレーションを実行できます。` : ""}
        </div>

    `;
}


/* ==================================================
   スタミナ・時間・コスト
================================================== */




/* ==================================================
   欲しいものリスト
================================================== */

/* ==================================================
   スタミナ回復
================================================== */


/* ==================================================
   HTMLエスケープ
================================================== */

function escapeHtml(value) {

    return String(value)

        .replace(
            /&/g,
            "&amp;"
        )

        .replace(
            /</g,
            "&lt;"
        )

        .replace(
            />/g,
            "&gt;"
        )

        .replace(
            /"/g,
            "&quot;"
        )

        .replace(
            /'/g,
            "&#039;"
        );
}


/* ==================================================
   初期化
================================================== */

function initialize() {
    normalizeHistoryGroups();

    if (
        items.length > 0
    ) {

        currentItemId =
            items[0].id;


        document.getElementById(
            "trialCount"
        ).value =
            items[0].trials || 0;
    }


    renderItems();

    renderHistory();

    updateCalculation();

}


initialize();


function exportAppData() {
    const backup = {
        app: "drop-calculator",
        version: 2,
        exportedAt: new Date().toISOString(),
        items,
        history,
        historyGroups,
        selectedHistoryGroupId
    };

    const blob = new Blob(
        [JSON.stringify(backup, null, 2)],
        {type: "application/json"}
    );
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `drop-app-backup-${new Date().toISOString().slice(0,10)}.json`;
    document.body.appendChild(a);
    a.click();
    a.remove();
    URL.revokeObjectURL(url);
}

function importAppData(event) {
    const file = event.target.files?.[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = function() {
        try {
            const data = JSON.parse(reader.result);

            if (!data || !Array.isArray(data.items) || !Array.isArray(data.history)) {
                throw new Error("バックアップ形式が正しくありません。");
            }

            if (!confirm("現在のデータをバックアップの内容で置き換えます。よろしいですか？")) {
                event.target.value = "";
                return;
            }

            items = data.items.map(item => ({
                ...item,
                dropCount: Math.max(1, Math.floor(Number(item.dropCount) || 1))
            }));

            history = data.history.map(result => ({
                ...result,
                groupId: result.groupId || null
            }));

            historyGroups =
                Array.isArray(data.historyGroups) ? data.historyGroups : [];

            selectedHistoryGroupId =
                data.selectedHistoryGroupId || "all";

            normalizeHistoryGroups();

            localStorage.setItem("dropItems", JSON.stringify(items));
            localStorage.setItem("dropHistory", JSON.stringify(history));
            localStorage.setItem("dropHistoryGroups", JSON.stringify(historyGroups));
            localStorage.setItem("selectedDropHistoryGroup", JSON.stringify(selectedHistoryGroupId));

            currentItemId = items.length ? items[0].id : null;
            renderItems();
            renderHistory();
            updateCalculation();

            alert("データを復元しました。");
        } catch (error) {
            alert("データを読み込めませんでした。\n" + error.message);
        }
        event.target.value = "";
    };
    reader.readAsText(file);
}

function editHistoryResult(id) {
    const result = history.find(r => String(r.id) === String(id));
    if (!result) return;

    const item = items.find(i => String(i.id) === String(result.itemId));
    const itemName = item?.name || result.itemName || "不明なアイテム";

    const backdrop = document.createElement("div");
    backdrop.className = "modal-backdrop";
    backdrop.innerHTML = `
        <div class="modal-card">
            <h3> 保存結果を編集</h3>
            <div style="padding:8px 0 12px;"><strong>${escapeHtml(itemName)}</strong></div>

            <label>試行回数</label>
            <input id="editHistoryTrials" type="number" min="0" step="1" value="${Number(result.trials) || 0}">

            <label>ドロップ個数</label>
            <input id="editHistoryDrops" type="number" min="0" step="1" value="${Number(result.drops) || 0}">

            <label>メモ</label>
            <textarea id="editHistoryMemo" rows="4">${escapeHtml(result.memo || "")}</textarea>

            <div class="modal-actions">
                <button class="btn" onclick="this.closest('.modal-backdrop').remove()">キャンセル</button>
                <button class="btn btn-primary" onclick="saveEditedHistory('${String(result.id).replace(/'/g, "\\'")}')">保存</button>
            </div>
        </div>
    `;

    document.body.appendChild(backdrop);

    backdrop.addEventListener("click", function(e) {
        if (e.target === backdrop) backdrop.remove();
    });
}

function saveEditedHistory(id) {
    const result = history.find(r => String(r.id) === String(id));
    if (!result) return;

    const trials = Math.max(
        0,
        Math.floor(Number(document.getElementById("editHistoryTrials").value) || 0)
    );
    const drops = Math.max(
        0,
        Math.floor(Number(document.getElementById("editHistoryDrops").value) || 0)
    );
    const memo = document.getElementById("editHistoryMemo").value;

    if (trials === 0 && drops > 0) {
        alert("試行回数が0のときはドロップ個数を0にしてください。");
        return;
    }

    result.trials = trials;
    result.drops = drops;
    result.actualRate = trials > 0 ? drops / trials : 0;
    result.memo = memo;

    localStorage.setItem("dropHistory", JSON.stringify(history));
    document.querySelector(".modal-backdrop")?.remove();
    renderHistory();
}

</script>

</body>
</html>

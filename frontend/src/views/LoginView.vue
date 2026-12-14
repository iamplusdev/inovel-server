<script setup lang="ts">
/**
 * 登录 / 首次初始化 / 忘记密码 / 恢复码 —— 对齐旧版 auth 流程。
 * 面板互斥：login | setup | forgot | recovery
 */
import { computed, onMounted, reactive, ref } from "vue";
import { useRouter } from "vue-router";
import { ElMessage } from "element-plus";
import { useAuthStore } from "@/stores/auth";

type Pane = "login" | "setup" | "forgot" | "recovery";

const router = useRouter();
const auth = useAuthStore();

const pane = ref<Pane>("login");
const loading = ref(false);
const errorMsg = ref("");
const recoveryCode = ref("");

const loginForm = reactive({ username: "", password: "" });
const setupForm = reactive({ username: "", password: "", password2: "" });
const forgotForm = reactive({ recovery_code: "", username: "", new_password: "" });

const subtitle = computed(() => {
  if (auth.setupRequired || pane.value === "setup") return "首次使用 · 请创建管理账号";
  if (pane.value === "forgot") return "使用恢复码重设账号";
  if (pane.value === "recovery") return "请立即保存恢复码";
  return "管理后台 · 账号登录";
});

function show(p: Pane) {
  pane.value = p;
  errorMsg.value = "";
}

function fail(msg: string) {
  errorMsg.value = msg || "操作失败";
}

onMounted(async () => {
  try {
    const st = await auth.fetchStatus();
    if (st.setup_required) {
      show("setup");
      return;
    }
    // 已有会话则直接进入后台
    if (await auth.tryRestore()) {
      router.replace({ name: "library" });
    }
  } catch (e) {
    fail(e instanceof Error ? e.message : "无法连接服务器");
  }
});

async function doLogin() {
  const username = loginForm.username.trim();
  const password = loginForm.password;
  if (!username || !password) return fail("请输入用户名和密码");
  loading.value = true;
  errorMsg.value = "";
  try {
    loginForm.password = "";
    await auth.login(username, password);
    ElMessage.success("登录成功");
    router.replace({ name: "library" });
  } catch (e) {
    const msg = e instanceof Error ? e.message : "登录失败";
    if (msg.includes("尚未设置") || msg.includes("创建")) {
      show("setup");
      fail("首次使用请先创建账号（下方表单）");
    } else {
      fail(msg);
    }
  } finally {
    loading.value = false;
  }
}

async function doSetup() {
  const username = setupForm.username.trim();
  const password = setupForm.password;
  if (!username) return fail("请填写用户名");
  if (!password || password.length < 6) return fail("密码至少 6 位");
  if (password !== setupForm.password2) return fail("两次密码不一致");
  loading.value = true;
  errorMsg.value = "";
  try {
    const res = await auth.setup(username, password);
    setupForm.password = "";
    setupForm.password2 = "";
    if (res.recovery_code) {
      recoveryCode.value = res.recovery_code;
      show("recovery");
      ElMessage.success("账号已创建，请保存恢复码");
    } else {
      router.replace({ name: "library" });
    }
  } catch (e) {
    fail(e instanceof Error ? e.message : "创建失败");
  } finally {
    loading.value = false;
  }
}

async function doForgot() {
  const code = forgotForm.recovery_code.trim();
  const password = forgotForm.new_password;
  if (!code) return fail("请填写恢复码");
  if (!password || password.length < 6) return fail("新密码至少 6 位");
  loading.value = true;
  errorMsg.value = "";
  try {
    const res = await auth.forgot({
      recovery_code: code,
      username: forgotForm.username.trim() || null,
      new_password: password,
    });
    forgotForm.new_password = "";
    if (res.recovery_code) {
      recoveryCode.value = res.recovery_code;
      show("recovery");
      ElMessage.success("已重设账号，恢复码已更换");
    } else {
      router.replace({ name: "library" });
    }
  } catch (e) {
    fail(e instanceof Error ? e.message : "重设失败");
  } finally {
    loading.value = false;
  }
}

async function copyRecovery() {
  try {
    await navigator.clipboard.writeText(recoveryCode.value);
    ElMessage.success("已复制恢复码");
  } catch {
    ElMessage.warning("复制失败，请手动选择文本复制");
  }
}

function enterApp() {
  router.replace({ name: "library" });
}
</script>

<template>
  <div class="login-page">
    <div class="login-bg" aria-hidden="true" />
    <el-card class="login-card" shadow="never">
      <div class="brand">
        <span class="brand-mark">爱</span>
        <div>
          <h1>爱小说</h1>
          <p class="subtitle">{{ subtitle }}</p>
        </div>
      </div>

      <!-- 登录 -->
      <el-form v-if="pane === 'login'" label-position="top" @submit.prevent="doLogin">
        <el-form-item label="用户名">
          <el-input
            v-model="loginForm.username"
            autocomplete="username"
            placeholder="用户名"
            @keyup.enter="doLogin"
          />
        </el-form-item>
        <el-form-item label="密码">
          <el-input
            v-model="loginForm.password"
            type="password"
            show-password
            autocomplete="current-password"
            placeholder="密码"
            @keyup.enter="doLogin"
          />
        </el-form-item>
        <button type="button" class="block-btn" :disabled="loading" @click="doLogin">
          {{ loading ? "登录中…" : "登录" }}
        </button>
        <div class="auth-links">
          <el-button link type="primary" @click="show('forgot')">忘记密码</el-button>
        </div>
      </el-form>

      <!-- 首次初始化 -->
      <el-form v-else-if="pane === 'setup'" label-position="top" @submit.prevent="doSetup">
        <p class="hint">首次使用：输入的用户名和密码将设为管理账号，请妥善保管。</p>
        <el-form-item label="用户名">
          <el-input v-model="setupForm.username" autocomplete="username" placeholder="例如 admin" />
        </el-form-item>
        <el-form-item label="密码（至少 6 位）">
          <el-input
            v-model="setupForm.password"
            type="password"
            show-password
            autocomplete="new-password"
          />
        </el-form-item>
        <el-form-item label="确认密码">
          <el-input
            v-model="setupForm.password2"
            type="password"
            show-password
            autocomplete="new-password"
          />
        </el-form-item>
        <button type="button" class="block-btn" :disabled="loading" @click="doSetup">
          {{ loading ? "创建中…" : "创建账号并进入" }}
        </button>
      </el-form>

      <!-- 忘记密码 -->
      <el-form v-else-if="pane === 'forgot'" label-position="top" @submit.prevent="doForgot">
        <p class="hint">
          使用初始化时保存的恢复码重设账号。若已丢失，请在服务器执行
          <code>python reset_auth.py</code>。
        </p>
        <el-form-item label="恢复码">
          <el-input
            v-model="forgotForm.recovery_code"
            placeholder="XXXX-XXXX-XXXX-XXXX"
            class="mono"
          />
        </el-form-item>
        <el-form-item label="新用户名（可选，留空不变）">
          <el-input v-model="forgotForm.username" autocomplete="username" />
        </el-form-item>
        <el-form-item label="新密码（至少 6 位）">
          <el-input
            v-model="forgotForm.new_password"
            type="password"
            show-password
            autocomplete="new-password"
          />
        </el-form-item>
        <button type="button" class="block-btn" :disabled="loading" @click="doForgot">
          {{ loading ? "重设中…" : "重设并登录" }}
        </button>
        <div class="auth-links">
          <el-button link type="primary" @click="show('login')">返回登录</el-button>
        </div>
      </el-form>

      <!-- 恢复码展示 -->
      <div v-else class="recovery-pane">
        <el-alert
          type="warning"
          :closable="false"
          title="请立即保存恢复码，离开本页面后无法再次查看！"
          class="mb12"
        />
        <div class="recovery-box mono">{{ recoveryCode }}</div>
        <div class="row-btns">
          <el-button @click="copyRecovery">复制恢复码</el-button>
          <el-button type="primary" @click="enterApp">我已保存，进入后台</el-button>
        </div>
      </div>

      <el-alert
        v-if="errorMsg"
        type="error"
        :closable="false"
        :title="errorMsg"
        class="mb12"
      />

      <p v-if="pane !== 'recovery'" class="hint">
        也可在服务器执行 <code>python reset_auth.py</code> 紧急重置账号。
      </p>
    </el-card>
  </div>
</template>

<style scoped>
.login-page {
  position: relative;
  min-height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 24px;
  overflow: hidden;
  background: var(--color-bg);
}

.login-bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(560px 420px at 18% 12%, rgba(2, 132, 199, 0.14), transparent 70%),
    radial-gradient(520px 400px at 84% 88%, rgba(14, 165, 233, 0.12), transparent 72%);
}

.login-card {
  position: relative;
  z-index: 1;
  width: 404px;
  max-width: 100%;
  border-radius: var(--radius-xl);
  border: 1px solid var(--color-border);
  background: var(--color-surface);
  box-shadow: var(--shadow-lg);
  padding: 8px 4px 4px;
  color: var(--color-text);
}

.login-card :deep(.el-card__body) {
  padding: 26px 28px 22px;
}

.login-card .brand h1 {
  color: var(--color-text);
}

.login-card :deep(.el-form .el-form-item__label),
.login-card :deep(.el-form-item__label),
.login-card :deep(label.el-form-item__label) {
  color: var(--color-text-2) !important;
  font-weight: 600;
  font-size: 13px;
  line-height: 1.4;
}

.login-card .brand .subtitle,
.login-card .hint {
  color: var(--color-text-3);
}

.login-card :deep(.el-button.is-link) {
  color: var(--color-accent);
  font-weight: 500;
}

.login-card :deep(.el-button.is-link:hover) {
  color: var(--color-accent-hover);
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  margin: 4px 0 18px;
}

.brand h1 {
  margin: 0;
  font-size: 22px;
  font-weight: 700;
  letter-spacing: 0.5px;
}

.brand .subtitle {
  margin: 4px 0 0;
  font-size: 12px;
}

.brand-mark {
  width: 50px;
  height: 50px;
  border-radius: 14px;
  background: linear-gradient(135deg, #38bdf8, #0284c7);
  color: #fff;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  font-weight: 700;
  font-size: 20px;
  box-shadow: 0 8px 20px rgba(2, 132, 199, 0.3);
}

.login-card :deep(.el-form-item) {
  margin-bottom: 16px;
}

.block-btn {
  width: 100%;
  height: 44px;
  border: none;
  border-radius: var(--radius-md);
  background: var(--color-accent);
  color: #fff;
  font-size: 15px;
  font-weight: 600;
  font-family: inherit;
  margin-top: 6px;
  cursor: pointer;
  transition: background var(--duration) ease, box-shadow var(--duration) ease;
  box-shadow: 0 8px 20px rgba(2, 132, 199, 0.24);
}

.block-btn:hover:not(:disabled) {
  background: var(--color-accent-hover);
}

.block-btn:disabled {
  opacity: 0.65;
  cursor: not-allowed;
}

.auth-links {
  margin-top: 10px;
  text-align: center;
}

.hint {
  font-size: 12px;
  line-height: 1.6;
  margin: 10px 0 0;
}

.recovery-box {
  background: var(--color-surface-2);
  border: 1.5px dashed var(--color-accent);
  border-radius: var(--radius-md);
  padding: 18px;
  text-align: center;
  font-size: 18px;
  font-weight: 600;
  letter-spacing: 1px;
  word-break: break-all;
  margin: 8px 0 14px;
  color: var(--color-text);
}

.row-btns {
  display: flex;
  gap: 8px;
  justify-content: flex-end;
  flex-wrap: wrap;
}

.mb12 {
  margin-bottom: 12px;
}

.login-card code {
  font-family: var(--font-mono);
  background: var(--color-accent-soft);
  color: var(--color-accent);
  padding: 1px 6px;
  border-radius: 4px;
  font-size: 11px;
}

@media (max-width: 576px) {
  .login-page {
    padding: 16px;
    justify-content: center;
    align-items: flex-start;
    padding-top: 48px;
  }

  .login-card :deep(.el-card__body) {
    padding: 18px 16px 16px;
  }

  .brand h1 {
    font-size: 20px;
  }
}
</style>

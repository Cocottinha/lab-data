<script setup>
import ImagemComLoader from '@/components/ImagemComLoader.vue';
import axios from 'axios';
import { ref, onMounted, watch, computed } from 'vue';
import { useRouter } from 'vue-router'; // Import the useRouter hook

const posts = ref([]);
const tagsDisponiveis = ref([]);
const currentPage = ref(1);
const lastPage = ref(1);
const isLoading = ref(true);
const searchQuery = ref('');
const sortOption = ref('');
const perPage = ref(10); // Default items per page
const router = useRouter();
const isAdmin = ref(false); // Assuming you have a way to determine if the user is an admin

const selectedTag = ref('');

// const checkImageExists = async (imageUrl) => {
//   try {
//     const response = await fetch(imageUrl);
//     return response.ok;
//   } catch (error) {
//     return false;
//   }
// };
const checkAdminStatus = () => {
  // Substitua 'user-role' pela chave real que você usa para salvar o cargo do usuário
  const role = localStorage.getItem('user-type'); 
  isAdmin.value = role === 'admin'; 
};
const getTags = async () => {
  try {
    const response = await axios.get(`${process.env.VUE_APP_API_URL}/tags`, {
      headers: {
        'Authorization': `Bearer ${localStorage.getItem("auth-token")}`,
      }
    });
    tagsDisponiveis.value = response.data.Dados || response.data;
  } catch (error) {
    console.error('Error fetching tags:', error);
    tagsDisponiveis.value = [];
  }
};
const projetosFiltrados = computed(() => {
  // Se não tem tag selecionada, mostra todos os projetos da paginação normal
  if (!selectedTag.value) {
    return posts.value;
  }

  // 1. Encontra o objeto completo da Tag que o usuário escolheu no select
  const tagObjeto = tagsDisponiveis.value.find(t => t.id == selectedTag.value);
  if (!tagObjeto) return posts.value;

  // 2. Pega os projetos vinculados a essa tag específica
  const listaProjetosDaTag = tagObjeto.projetos || tagObjeto.projects || [];

  // 3. Mapeia os IDs dos projetos que pertencem a essa tag (exatamente como você fez no gerenciador)
  const idsProjetosVinculados = listaProjetosDaTag.map(p => {
    if (p.projeto_id) return p.projeto_id;
    if (p.id) return p.id;
    if (p.pivot) return p.pivot.projeto_id || p.pivot.id;
    return null;
  });

  // 4. Só deixa passar no grid o post cujo projeto_id esteja nessa lista de IDs da tag
  return posts.value.filter(post => idsProjetosVinculados.includes(post.projeto_id));
});

const getPosts = async (page = 1, query = '', sort = '') => {
  isLoading.value = true;
  try {
    const response = await axios.get(
      `${process.env.VUE_APP_APIPROJETOS}?page=${page}&search=${query}&sort=${sort}&perPage=${perPage.value}`,
      {
        headers: {
          'Accept': 'application/json',
          'Content-Type': 'application/json; charset=utf-8',
          'Authorization': `Bearer ${localStorage.getItem("auth-token")}`,
          'Access-Control-Allow-Origin': '*',
        }
      }
    );

    if (response.status !== 200) {
      throw new Error('Failed to fetch posts');
    }

    const dadosRetornados = response.data.Dados;

    // Se vier paginado do Laravel, pega o '.data', se vier array direto, usa ele mesmo
    posts.value = dadosRetornados.data ? dadosRetornados.data : dadosRetornados;

    console.log("Projetos carregados:", posts.value);

    currentPage.value = dadosRetornados.current_page || 1;
    lastPage.value = dadosRetornados.last_page || 1;

    // for (const item of posts.value) {
    //   const imageUrl = `/files/ftp/${item.projeto_id}/${item.projeto_id}${item.extensao_imagem}`;
    //   item.imageExists = await checkImageExists(imageUrl);
    // }
  } catch (error) {
    console.error('Error fetching posts:', error);

    if (error.response && error.response.status === 401) {
      alert("Unauthorized access. Redirecting to login page.");
      router.push('/login');
    }
  } finally {
    isLoading.value = false;
  }
};

const searchPosts = () => {
  const query = searchQuery.value.trim();
  getPosts(1, query || '', sortOption.value);
};

const nextPage = () => {
  if (currentPage.value < lastPage.value) {
    getPosts(currentPage.value + 1, searchQuery.value, sortOption.value);
  }
};

const prevPage = () => {
  if (currentPage.value > 1) {
    getPosts(currentPage.value - 1, searchQuery.value, sortOption.value);
  }
};

onMounted(() => {
  getPosts();
  getTags();
  checkAdminStatus();
});

watch(perPage, () => {
  getPosts(1, searchQuery.value, sortOption.value); // Reset to the first page when perPage changes
});

function formatDateToBrazilian(dateString) {
  const date = new Date(dateString);
  const day = String(date.getDate()).padStart(2, '0');
  const month = String(date.getMonth() + 1).padStart(2, '0');
  const year = date.getFullYear();

  return `${day}/${month}/${year}`;
}

</script>

<template>
  <div class="posts">
    <div class="search-bar">
      <div class="tabela">
        <div class="pesquisa">
          <input type="text" v-model="searchQuery" placeholder="Buscar projetos..." @keyup.enter="searchPosts" />
          <button @click="searchPosts">Buscar</button>
        </div>

        <div class="ordenar">
          <div v-if="isAdmin" class="vrau tag-striper">
            <label>Tag:</label>
            <select v-model="selectedTag">
              <option value="">Todas as Tags</option>
              <option v-for="tag in tagsDisponiveis" :key="tag.id" :value="tag.id">
                {{ tag.name }}
              </option>
            </select>
          </div>
          <div class="vrau">
            <label>Ordernar por:</label>
          <select v-model="sortOption" @change="searchPosts">
            <option value="">Nenhum</option>
            <option value="date_asc">Data (Antiga → Nova)</option>
            <option value="date_desc">Data (Nova → Antiga)</option>
            <option value="name_asc">Nome (A → Z)</option>
            <option value="name_desc">Nome (Z → A)</option>
          </select>
          </div>
          <div class="vrau">
            <label>Itens por página:</label>
          <select v-model="perPage">
            <option :value="5">5</option>
            <option :value="10">10</option>
            <option :value="15">15</option>
            <option :value="30">30</option>
          </select>
          </div>
          
        </div>
      </div>
    </div>
  </div>

  <div v-if="isLoading" class="grid">
  <div v-for="n in perPage" :key="n" class="postItem skeleton-card" aria-hidden="true">
    <div class="skeleton-img"></div>
    <div class="info">
      <div class="skeleton-line skeleton-title"></div>
      <div class="skeleton-line skeleton-text"></div>
      <div class="skeleton-line skeleton-text-sm"></div>
    </div>
  </div>
</div>
  <div v-else class="grid">
    <div class="postItem" v-for="item in projetosFiltrados" :key="item.projeto_id"
      @click="$router.push(`/post/${item.projeto_id}`)">
      <!-- <img v-if="item.imageExists" :src="`/files/ftp/${item.projeto_id}/${item.nome_imagem}${item.extensao_imagem}`"
        width="80%" height="75%" class="imgCard" :title="`${item.nome_projeto}`" /> -->
      <!-- <img v-else src="/files/notfound.png" width="80%" height="75%" class="imgCard" /> -->
       <ImagemComLoader :src="`/files/ftp/${item.projeto_id}/${item.nome_imagem}${item.extensao_imagem}`"
        :alt="'Imagem do projeto'" mode="spinner" class="imgCard" />
      <div class="info">
        <h2>{{ item.nome_projeto }}</h2>
        <p>{{ item.nome_autor }}</p>
        <p>{{ formatDateToBrazilian(item.created_at) }}</p>
      </div>
    </div>
  </div>

  <div class="pagination" v-if="!isLoading">
    <button :disabled="currentPage === 1" @click="prevPage">Anterior</button>
    <span>Página {{ currentPage }} de {{ lastPage }}</span>
    <button :disabled="currentPage === lastPage" @click="nextPage">Próxima</button>
  </div>

</template>


<style lang="scss" scoped>
$bgColor: rgb(250 250 250);
.skeleton-card {
  pointer-events: none;
}

.skeleton-img,
.skeleton-line {
  background: linear-gradient(90deg, #e6e9ef 25%, #f4f6f9 50%, #e6e9ef 75%);
  background-size: 200% 100%;
  animation: pulse-loading 1.4s infinite linear;
  border-radius: 6px;
}

.skeleton-img {
  width: calc(100% - 20px);
  height: 235px;
  margin: 10px 10px 0 10px;
}

.skeleton-title {
  height: 20px;
  width: 75%;
  margin: 12px 0 8px 10px;
}

.skeleton-text {
  height: 14px;
  width: 55%;
  margin: 6px 0 6px 10px;
}

.skeleton-text-sm {
  height: 12px;
  width: 35%;
  margin: 6px 0 10px 10px;
}

@keyframes pulse-loading {
  0% { background-position: 200% 0; }
  100% { background-position: -200% 0; }
}
.pesquisa {
  display: flex;
  flex-direction: row;
  justify-content: center;
  gap: 10px;
}
.vrau{
  overflow: visible;
    white-space: wrap;
    label{
      padding: 5px;
    }
}
.ordenar{
  gap: 10px;
  display: flex;
  justify-content: center;
}
.tabela {
  label {
    padding: 5px;
  }

  padding: 10px;
  display: flex;
  flex-direction: row;
  gap: 10px;
}

.search-bar {
  display: flex;
  justify-content: center;
  gap: 10px;
}

.search-bar label {
  padding: 12px;
}

.search-bar input {
  width: 300px;
  padding: 10px;
  font-size: 16px;
  border: 1px solid #ccc;
  border-radius: 5px;
  min-height: 44px;
}

.search-bar select {
  padding: 10px;
  font-size: 16px;
  border: 1px solid #ccc;
  border-radius: 5px;
  background-color: white;
  min-width: 120px;
  cursor: pointer;
}

.search-bar select:hover {
  border-color: #0056b3;
}

.search-bar button {
  padding: 10px 20px;
  font-size: 16px;
  background-color: #bbbaba;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  min-height: 44px;
}

.search-bar button:hover {
  background-color: #0056b3;
}

.pagination {
  display: flex;
  justify-content: center;
  margin-top: 20px;
  margin-bottom: 40px;
  gap: 10px;
}

span {
  padding: 5px;
}

button {
  cursor: pointer;
  padding: 0px;

  border-radius: 20px;
  border: none;
  padding: 5px;
}

button:hover {
  background: -webkit-linear-gradient(360deg, var(--labcolor), #00f0ff);
  color: white;
}

button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.posts {
  display: flex;
  flex-direction: column;
  flex-wrap: wrap;
}

.loading {
  text-align: center;
  font-size: 20px;
  margin: 20px;
  /* Add margin for aesthetics */
}

.grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  margin-top: 4%;
  gap: 50px;
  padding-left: 0px;
  margin-bottom: 50px;
  place-items: center;
}

.imgCard {
  width: 100%;
  height: 305px;
  max-height: 305px;
  display: block;
  overflow: hidden;
  padding: 10px 10px 0 10px;
  box-sizing: border-box;
}

.postItem {
  width: 320px;
  height: 400px;
  cursor: pointer;
  background-color: $bgColor;
  // background-color: aqua;
  transition: transform 0.3s;
  border-radius: 0px;
  -webkit-box-shadow: 3px 3px 9px 1px rgba(0, 0, 0, 0.5);
  -moz-box-shadow: 3px 3px 9px 1px rgba(0, 0, 0, 0.5);
  box-shadow: 3px 3px 9px 1px rgba(0, 0, 0, 0.5);
}

.info {
  padding-left: 5px;
  margin-bottom: 5px;
  padding-right: 20px;

  h2 {
    text-align: left;
    padding: 8px 0 5px 10px;
    overflow: hidden;
    white-space: nowrap;
    text-overflow: ellipsis;
    max-width: 300px;
  }

  p {
    text-align: left;
    padding-left: 11px;
    padding-bottom: 0;
  }
}

.postItem:hover {
  transform: scale(1.1);
  background: -webkit-linear-gradient(360deg, var(--labcolor), #00f0ff);
  color: white;

  p {
    color: white;
  }

  .info {
    padding-left: 5px;
    margin-bottom: 5px;
    padding-right: 20px;

    h2 {
      text-align: left;
      padding: 8px 0 5px 10px;
      white-space: wrap;
      overflow: auto;
      text-overflow: inherit;
      overflow-wrap: break-word;
    }

    p {
      visibility: hidden;
    }
  }
}

@media (max-width: 1700px) {
  .grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 1176px) {
  .grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .tabela {
    display: flex;
    flex-direction: column;
    width: 80%;
  }
}

@media (max-width: 840px) {
  .grid {
    place-items: center;
    padding-left: 0px;
    grid-template-columns: repeat(1, 1fr);
  }
}

@media (max-width: 616px) {
  .ordenar{
    flex-direction: column;
  }
}
@media (max-width: 540px){
  .tabela {
  display: flex;
  flex-direction: column;
  justify-content: center;
  max-width: 320px;
}
.vrau{
  max-width: 320px;
}
.ordenar{
  max-width: 320px;
}
.search-bar{
  justify-content: center;
}
}

@media (max-width: 420px) {
  .imgCard {
    width: 260px;
  }
  label{
    padding: 0px;
  }
  .search-bar {
    display: flex;
    flex-direction: row;
    justify-content: center;
    select, input, button{
      width: 212px;
    }
  }
  .vrau{
    width: 212px;
  }
.pesquisa{
  flex-direction: column;
  input{
    width: 212px;
  }
  button{
    width: 212px;
  }
}
.tabela{
  padding: 0px;
}
  .postItem {
    width: 260px;
  }
}
</style>

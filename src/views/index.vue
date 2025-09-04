<template>
  <div style="padding: 30px;">
    <!-- 折叠面板 -->
    <el-collapse v-model="activeName" accordion>
      <el-collapse-item title="静雅和谐，宜居学园" name="1">
        <div style="color: blueviolet;">于静雅中修养身心，于和谐中共同进步，打造宜居、宜学的成长家园。</div>
        <!-- <div>在界面中一致：所有的元素和结构需保持一致，比如：设计样式、图标和文本、元素的位置等。</div> -->
      </el-collapse-item>
      <el-collapse-item title="明净有序，自律致远" name="2">
        <div style="color: blueviolet;">明亮洁净的环境源于日常维护，井井有条的秩序始于每个人的严于律己，方能行稳致远。</div>
        <!-- <div>页面反馈：操作后，通过页面元素的变化清晰地展现当前状态。</div> -->
      </el-collapse-item>
      <el-collapse-item title="馨如我家，爱舍如家" name="3">
        <div style="color: blueviolet;">营造温馨如家般的温暖氛围，需要你我以主人翁之姿，珍惜并爱护这个共同的“家”。</div>
        <!-- <div>清晰明确：语言表达清晰且表意明确，让用户快速理解进而作出决策；</div> -->
        <!-- <div>帮助用户识别：界面简单直白，让用户快速识别而非回忆，减少用户记忆负担。</div> -->
      </el-collapse-item>
      <el-collapse-item title="学风拂舍，志存高远" name="4">
        <div style="color: blueviolet;">让优良的学习风气浸润宿舍每一个角落，激励我们于此涵养品格、砥砺学问、树立远大志向。</div>
        <!-- <div>结果可控：用户可以自由的进行操作，包括撤销、回退和终止当前操作等。</div> -->
      </el-collapse-item>
      <el-collapse-item title="安全为基，美好相伴" name="5">
        <div style="color: blueviolet;">以高度的安全意识为一切生活的基石，方能让青春的欢笑与美好的时光在此长久相伴。</div>
        <!-- <div>结果可控：用户可以自由的进行操作，包括撤销、回退和终止当前操作等。</div> -->
      </el-collapse-item>
    </el-collapse>

    <div style="width: 100%;">
      <!-- 饼图 -->
     <div id="bing" style="width:50%;height:400px;"></div>
    </div>
  </div>
</template>

<script>
import { listCells } from "@/api/prisoner/cells";
// import { listInmates} from "@/api/prisoner/inmates";
import * as echarts from 'echarts';
// import * as echarts from 'echarts/core';
 export default {
    data() {
      return {
        activeName: '1',
        // 饼图
        aqu:1,
        bqu:0,
        cqu:0,
        option:{
          title: {
            text: '宿舍楼分布',
            subtext: '',
            left: 'center'
          },
          tooltip: {
            trigger: 'item'
          },
          legend: {
            orient: 'vertical',
            left: 'left'
          },
          series: [
            {
              name: '学生数量',
              type: 'pie',
              radius: '50%',
              data: [
                { value: 3, name: 'A区' },
                { value: 2, name: 'B区' },
                { value: 4, name: 'C区' },
              ],
              emphasis: {
                itemStyle: {
                  shadowBlur: 10,
                  shadowOffsetX: 0,
                  shadowColor: 'rgba(0, 0, 0, 0.5)'
                }
              }
            }
          ]
        },
        // 饼图
        bingtuxinxi:[],
        // 查询参数
      queryParams: {
        pageNum: 1,
        pageSize: 50,
        firstName: null,
      },
      };
    },
    mounted() {
      this.getList();
      setTimeout(() => {
        this.bingtu();
      }, 500);
    },
    // beforeUpdate(){this.bingtu();},
    methods: {
      getList() {
      this.loading = true;
      listCells(this.queryParams).then(response => {
        console.log(123)
        console.log(response.rows)
        this.bingtuxinxi = response.rows;
        this.loading = false;
      });
    },
      bingtu() {
        // this.aqu=2
        for(const item of this.bingtuxinxi) {
          // console.log(item.blockNumber)
          if(item.blockNumber==0){this.aqu++}
          if(item.blockNumber==1){this.bqu++}
          if(item.blockNumber==2){this.cqu++}
        }
        // console.log(this.aqu);
        this.option.series[0].data[0].value=this.aqu
        this.option.series[0].data[1].value=this.bqu
        this.option.series[0].data[2].value=this.cqu
        var chartDom = document.getElementById('bing');
        var myChart = echarts.init(chartDom);
        this.option && myChart.setOption(this.option);
      },
    }
  }
</script>

<style>

</style>

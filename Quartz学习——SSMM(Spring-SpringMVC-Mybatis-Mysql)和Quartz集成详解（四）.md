通过前面的学习，你可能大致了解了Quartz，本篇博文为你打开学习SSMM+Quartz的旅程！欢迎上车，开始美好的旅程！
本篇是在SSM框架——Spring+SpringMVC+Mybatis的搭建教程这篇为基础上进行的
一：环境介绍

                工具：Eclipse+ Mysql
                框架：Spring+SpringMVC+Mybatis
                日志：logback
                构建工具：Maven
                单元测试：Junit4
                Quartz版本：2.2.1

二：SSMM+Quartz集成详解
1：概述

在之前**SSM框架**的基础集合Quartz写一个简单的Web项目，实现Quartz的动态添加，修改和删除功能！（这里只是对Cron类型的Trigger进行操作）

2:项目结构

![](http://img.blog.csdn.net/20170307163115982?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvdTAxMDY0ODU1NQ==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

3:初始化

在项目中找到初始化sql——quartz_test.sql ,导入自己的数据库中！初始化的表信息如下：

                qrtz_blob_triggers,
                qrtz_calendars, 
                qrtz_fired_triggers, 
                qrtz_locks, 
                qrtz_paused_trigger_grps, 
                qrtz_scheduler_state, 
                qrtz_simple_triggers, 
                qrtz_simprop_triggers,
                qrtz_triggers, 
                user_t

4：配置文件介绍

（1）：在ApplicationContext.xml中添加下面的配置：

                <bean name="quartzScheduler" class="org.springframework.scheduling.quartz.SchedulerFactoryBean" >
                        <property name="dataSource" ref ="dataSource" />       
                        <property name="applicationContextSchedulerContextKey" value="applicationContextKey"/>
                        <property name="configLocation" value="classpath:quartz.properties"/>           
                    </bean>

![](http://img.blog.csdn.net/20170307163415335?watermark/2/text/aHR0cDovL2Jsb2cuY3Nkbi5uZXQvdTAxMDY0ODU1NQ==/font/5a6L5L2T/fontsize/400/fill/I0JBQkFCMA==/dissolve/70/gravity/SouthEast)

（2）：添加quartz.properties配置文件

                # Default Properties file for use by StdSchedulerFactory
                # to create a Quartz Scheduler Instance, if a different
                # properties file is not explicitly specified.
                #

                #============================================================================
                # Configure Main Scheduler Properties
                #============================================================================
                org.quartz.scheduler.instanceName: quartzScheduler
                org.quartz.scheduler.instanceId = AUTO

                org.quartz.scheduler.rmi.export: false
                org.quartz.scheduler.rmi.proxy: false
                org.quartz.scheduler.wrapJobExecutionInUserTransaction: false
                #============================================================================
                # Configure ThreadPool
                #============================================================================
                org.quartz.threadPool.class: org.quartz.simpl.SimpleThreadPool
                org.quartz.threadPool.threadCount: 2
                org.quartz.threadPool.threadPriority: 5
                org.quartz.threadPool.threadsInheritContextClassLoaderOfInitializingThread: true

                org.quartz.jobStore.misfireThreshold: 60000
                #============================================================================
                # Configure JobStore
                #============================================================================

                #default config
                #org.quartz.jobStore.class: org.quartz.simpl.RAMJobStore
                #持久化配置
                org.quartz.jobStore.class:org.quartz.impl.jdbcjobstore.JobStoreTX
                org.quartz.jobStore.driverDelegateClass:org.quartz.impl.jdbcjobstore.StdJDBCDelegate
                org.quartz.jobStore.useProperties:true

                #============================================================================
                #havent cluster spring
                #============================================================================
                org.quartz.jobStore.isClustered = false  

                #数据库表前缀
                org.quartz.jobStore.tablePrefix:qrtz_
                #org.quartz.jobStore.dataSource:qzDS

                #============================================================================
                # Configure Datasources
                #============================================================================
                #JDBC驱动  Sping去管理dataSource ，这里不在配置数据源信息
                #org.quartz.dataSource.qzDS.driver:com.mysql.jdbc.Driver
                #org.quartz.dataSource.qzDS.URL:jdbc:mysql://localhost:3306/quartz_test
                #org.quartz.dataSource.qzDS.user:root
                #org.quartz.dataSource.qzDS.password:root
                #org.quartz.dataSource.qzDS.maxConnection:10

Service主要是对定时任务的一些操作！

                package org.ssm.dufy.service;

                public interface QuartzService {

                    /**
                     * addJob(方法描述：添加一个定时任务) <br />
                     * (方法适用条件描述： – 可选)
                     * 
                     * @param jobName
                     *            作业名称
                     * @param jobGroupName
                     *            作业组名称
                     * @param triggerName
                     *            触发器名称
                     * @param triggerGroupName
                     *            触发器组名称
                     * @param cls
                     *            定时任务的class
                     * @param cron
                     *            时间表达式 void
                     * @exception
                     * @since 1.0.0
                     */
                    public void addJob(String jobName, String jobGroupName,String triggerName, String triggerGroupName, Class cls, String cron);

                    /**
                     * 
                     * @param oldjobName 原job name
                     * @param oldjobGroup 原job group
                     * @param oldtriggerName 原 trigger name
                     * @param oldtriggerGroup 原 trigger group
                     * @param jobName
                     * @param jobGroup
                     * @param triggerName
                     * @param triggerGroup
                     * @param cron
                     */
                    public boolean modifyJobTime(String oldjobName,String oldjobGroup, String oldtriggerName, String oldtriggerGroup, String jobName, String jobGroup,String triggerName, String triggerGroup, String cron);

                    /**
                     * 修改触发器调度时间
                     * @param triggerName  触发器名称
                     * @param triggerGroupName  触发器组名称
                     * @param cron cron表达式
                     */
                    public void modifyJobTime(String triggerName,
                            String triggerGroupName, String cron);


                    /**
                     * 暂停指定的任务
                     * @param jobName 任务名称
                     * @param jobGroupName 任务组名称 
                     * @return
                     */
                    public void pauseJob(String jobName,String jobGroupName);

                    /**
                     * 恢复指定的任务
                     * @param jobName 任务名称
                     * @param jobGroupName 任务组名称 
                     * @return
                     */
                    public void resumeJob(String jobName,String jobGroupName);

                    /**
                     * 删除指定组任务
                     * @param jobName 作业名称
                     * @param jobGroupName 作业组名称
                     * @param triggerName 触发器名称
                     * @param triggerGroupName 触发器组名称
                     */
                    public void removeJob(String jobName, String jobGroupName,
                            String triggerName, String triggerGroupName);


                    /**
                     * 开始所有定时任务。启动调度器
                     */
                    public void startSchedule();

                    /**
                     * 关闭调度器
                     */
                    public void shutdownSchedule();
                }

任务类

                package org.ssm.dufy.job;

                import java.util.Date;

                import org.quartz.Job;
                import org.quartz.JobExecutionContext;
                import org.quartz.JobExecutionException;

                public class HelloWorldJob implements Job{


                    /**
                     * "0/5 * * * * ?  五秒运行一次 
                     */
                    @Override
                    public void execute(JobExecutionContext arg0) throws JobExecutionException {
                        System.out.println("----hello world---" + new Date());
                    }

                }

